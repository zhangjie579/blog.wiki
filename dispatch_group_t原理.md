### 总结
 1. 创建
    * 包装的semaphore, value = max
 2. leave
    * value + 1
    * value < 0, crash
    * value = max, 执行notify的block
 3. enter
    * value - 1
    * value < 0, crash
 4. notify
    * 用链表保存block
    * 等待value = max, 就执行block

### dispatch_group_create
```objc
/// 是包装的semaphore
dispatch_group_t dispatch_group_create(void) {
    dispatch_group_t dg = (dispatch_group_t)_dispatch_alloc(DISPATCH_VTABLE(group), sizeof(struct dispatch_semaphore_s));
    // semaphore.value = max
    _dispatch_semaphore_init(LONG_MAX, dg);
    return dg;
}
```

### dispatch_group_leave
```objc
// + 1
void dispatch_group_leave(dispatch_group_t dg) {
    dispatch_semaphore_t dsema = (dispatch_semaphore_t)dg;
    // 1.value + 1
    long value = dispatch_atomic_inc2o(dsema, dsema_value, release);
    // 2. value < 0, crash
    if (slowpath(value < 0)) {
        // crash
    }
    // 3.value = max, 执行notify block
    if (slowpath(value == LONG_MAX)) {
        (void)_dispatch_group_wake(dsema);
    }
}
```

### dispatch_group_enter
```objc
// - 1
void dispatch_group_enter(dispatch_group_t dg) {
    dispatch_semaphore_t dsema = (dispatch_semaphore_t)dg;
    // value - 1
    long value = dispatch_atomic_dec2o(dsema, dsema_value, acquire);
    //  < 0, crash
    if (slowpath(value < 0)) {
        // crash
    }
}
```

### dispatch_group_notify
```objc
void dispatch_group_notify(dispatch_group_t dg, dispatch_queue_t dq,
                           dispatch_block_t db) {
    dispatch_group_notify_f(dg, dq, _dispatch_Block_copy(db),
                            _dispatch_call_block_and_release);
}

void dispatch_group_notify_f(dispatch_group_t dg, dispatch_queue_t dq, void *ctxt,
                             void (*func)(void *)) {
    dispatch_semaphore_t dsema = (dispatch_semaphore_t)dg;
    // 1.创建dsn, 包装了notify的block
    dispatch_continuation_t prev, dsn = _dispatch_continuation_alloc();
    dsn->do_vtable = (void *)DISPATCH_OBJ_ASYNC_BIT;
    dsn->dc_data = dq;
    dsn->dc_ctxt = ctxt;
    dsn->dc_func = func;
    dsn->do_next = NULL;
    _dispatch_retain(dq);
    // 2.获取notify的链表
    prev = dispatch_atomic_xchg2o(dsema, dsema_notify_tail, dsn, release);
    // 3.有
    if (fastpath(prev)) {
        // 设置它为tail尾的next
        prev->do_next = dsn;
    } else {
        // 4.没有
        
        // 4.1.设置head = dsn
        dispatch_atomic_store2o(dsema, dsema_notify_head, dsn, seq_cst);
        dispatch_atomic_barrier(seq_cst); // <rdar://problem/11750916>
        // 4.2.value = max, 唤醒
        if (dispatch_atomic_load2o(dsema, dsema_value, seq_cst) == LONG_MAX) {
            _dispatch_group_wake(dsema);
        }
    }
}
```

### _dispatch_group_wake - 唤醒
```objc
/// 唤醒执行notify的blocks
static long _dispatch_group_wake(dispatch_semaphore_t dsema) {
    dispatch_continuation_t next, head, tail = NULL;
    long rval;
    
    // 1.设置notify链表的head为nil, 并且返回之前的head
    head = dispatch_atomic_xchg2o(dsema, dsema_notify_head, NULL, relaxed);
    // 2.如果有head, tail也设置为nil, 并把之前的赋值给tail
    if (head) {
        tail = dispatch_atomic_xchg2o(dsema, dsema_notify_tail, NULL, relaxed);
    }
    // 3.dsema_group_waiters = 0, 并返回之前的dsema_group_waiters
    rval = (long)dispatch_atomic_xchg2o(dsema, dsema_group_waiters, 0, relaxed);
    // 4.之前有dsema_group_waiters等待信号的数量, 唤醒它们semaphore_signal
    if (rval) {
        // 获取semaphore_t
        _dispatch_semaphore_create_port(&dsema->dsema_port);
        do {
            // 唤醒
            kern_return_t kr = semaphore_signal(dsema->dsema_port);
            DISPATCH_SEMAPHORE_VERIFY_KR(kr);
        } while (--rval);
    }
    // 5.有notify block链表
    if (head) {
        // async group notify blocks
        do {
            // 5.1.获取next
            next = fastpath(head->do_next);
            // 5.2.没有了next, 并且头 != 尾, 这种情况肯定存在问题
            if (!next && head != tail) {
                while (!(next = fastpath(head->do_next))) {
                    dispatch_hardware_pause();
                }
            }
            dispatch_queue_t dsn_queue = (dispatch_queue_t)head->dc_data;
            // 异步queue执行notify的block
            dispatch_async_f(dsn_queue, head->dc_ctxt, head->dc_func);
        } while ((head = next));
    }
    return 0;
}

```
