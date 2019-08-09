### 总结
 1. 创建
    * value < 0, 失败
 2. wait
    * value - 1
    * value >= 0 -> 返回
    * 超时情况
        * now: value + 1, 返回超时信号
        * forever: 等待signal信号唤醒
        * default: 调用内核方法semaphore_timedwait计时等待，直到有信号到来或者超时了
 3. signal
    * value + 1
    * 处理value情况
        * 当 > 0 - 直接返回
        * = min - crash❌
        * < 0 - semaphore_signal唤醒

### dispatch_semaphore_s 结构体
```objc
struct dispatch_semaphore_s {
    // 头部数据
    DISPATCH_STRUCT_HEADER(semaphore);
    semaphore_t dsema_port;

    // 最开始的value, 为了让group的value与它比较，相等执行notify block
    long dsema_orig;
    // value
    long volatile dsema_value;
    union {
        long volatile dsema_sent_ksignals;
        // group等待唤醒的count
        long volatile dsema_group_waiters;
    };
    // 是notify blocks的链表
    struct dispatch_continuation_s *volatile dsema_notify_head; // 头
    struct dispatch_continuation_s *volatile dsema_notify_tail; // 尾
};
```

### dispatch_semaphore_create
```objc
dispatch_semaphore_t dispatch_semaphore_create(long value) {
    dispatch_semaphore_t dsema;
    
    // 1.value < 0, 创建失败❌
    if (value < 0) {
        return NULL;
    }
    
    // 2.分配内存 _dispatch_semaphore_vtable
    dsema = (dispatch_semaphore_t)_dispatch_alloc(DISPATCH_VTABLE(semaphore),
                                                  sizeof(struct dispatch_semaphore_s) -
                                                  sizeof(dsema->dsema_notify_head) -
                                                  sizeof(dsema->dsema_notify_tail));
    // 3.init
    _dispatch_semaphore_init(value, dsema);
    return dsema;
}

static void _dispatch_semaphore_init(long value, dispatch_object_t dou) {
    dispatch_semaphore_t dsema = dou._dsema;
    
    dsema->do_next = (dispatch_semaphore_t)DISPATCH_OBJECT_LISTLESS;
    dsema->do_targetq = dispatch_get_global_queue(
                                                  DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
    dsema->dsema_value = value;
    dsema->dsema_orig = value;
}
```

### dispatch_semaphore_signal
```objc
long dispatch_semaphore_signal(dispatch_semaphore_t dsema) {
    // 1.semaphore.value + 1
    long value = dispatch_atomic_inc2o(dsema, dsema_value, release);
    // 2. > 0 直接返回
    if (fastpath(value > 0)) {
        return 0;
    }
    // 3.太小了, crash
    if (slowpath(value == LONG_MIN)) {
        // crash
    }
    // 4. <= 0
    return _dispatch_semaphore_signal_slow(dsema);
}

long _dispatch_semaphore_signal_slow(dispatch_semaphore_t dsema) {
    _dispatch_semaphore_create_port(&dsema->dsema_port);
    // signal唤醒
    kern_return_t kr = semaphore_signal(dsema->dsema_port);
    return 1;
}
```

### dispatch_semaphore_wait
```objc
long dispatch_semaphore_wait(dispatch_semaphore_t dsema, dispatch_time_t timeout) {
    // 1.dsema_value - 1
    long value = dispatch_atomic_dec2o(dsema, dsema_value, acquire);
    // 2. >= 0, 直接返回
    if (fastpath(value >= 0)) {
        return 0;
    }
    // 3. < 0
    return _dispatch_semaphore_wait_slow(dsema, timeout);
}

static long _dispatch_semaphore_wait_slow(dispatch_semaphore_t dsema,
                                          dispatch_time_t timeout) {
    long orig;
    
    mach_timespec_t _timeout;
    kern_return_t kr;

again:
    //只要dsema->dsema_sent_ksignals不为零就会进入循环
    /* dispatch_atomic_cmpxchg2o(dsema, dsema_sent_ksignals, orig, orig - 1)
     dsema->dsema_sent_ksignals如果等于orig，则将orig - 1赋值给dsema_sent_ksignals, 并且返回true，否则返回false
     */
    //如果返回true，说明又获取了资源
    orig = dsema->dsema_sent_ksignals;
    while (orig) {
        if (dispatch_atomic_cmpxchgvw2o(dsema, dsema_sent_ksignals, orig,
                                        orig - 1, &orig, relaxed)) {
            return 0;
        }
    }
    
    // 创建semaphore_t
    _dispatch_semaphore_create_port(&dsema->dsema_port);

    switch (timeout) {
        case DISPATCH_TIME_NOW:
            orig = dsema->dsema_value;
            while (orig < 0) {
                // 对其加一并返回超时信号KERN_OPERATION_TIMED_OUT
                // 原子性加一是为了抵消dispatch_semaphore_wait函数开始的减一操作
                if (dispatch_atomic_cmpxchgvw2o(dsema, dsema_value, orig, orig + 1,
                                                &orig, relaxed)) {
                    return KERN_OPERATION_TIMED_OUT;
                }
            }
        case DISPATCH_TIME_FOREVER: // 调用系统的semaphore_wait方法，直到收到signal调用, 它是死循环的调用, 有点像自旋锁
            do {
                kr = semaphore_wait(dsema->dsema_port);
            } while (kr == KERN_ABORTED);
        default: // 调用内核方法semaphore_timedwait计时等待，直到有信号到来或者超时了
            do {
                uint64_t nsec = _dispatch_timeout(timeout);
                _timeout.tv_sec = (typeof(_timeout.tv_sec))(nsec / NSEC_PER_SEC);
                _timeout.tv_nsec = (typeof(_timeout.tv_nsec))(nsec % NSEC_PER_SEC);
                kr = slowpath(semaphore_timedwait(dsema->dsema_port, _timeout));
            } while (kr == KERN_ABORTED);
    }
    goto again;
}
```


