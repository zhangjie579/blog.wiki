### hook方法外部调用
* 返回的AspectToken, 用于还原hook
* +、- 能够hook对象方法、类方法
```objc
@protocol AspectToken <NSObject>

/// 恢复hook之前
- (BOOL)remove;

@end

+ (id<AspectToken>)aspect_hookSelector:(SEL)selector
                      withOptions:(AspectOptions)options
                       usingBlock:(id)block
                            error:(NSError **)error {
    return aspect_add((id)self, selector, options, block, error);
}
- (id<AspectToken>)aspect_hookSelector:(SEL)selector
                      withOptions:(AspectOptions)options
                       usingBlock:(id)block
                            error:(NSError **)error {
    return aspect_add(self, selector, options, block, error);
}

/// 添加hook
static id aspect_add(id self, SEL selector, AspectOptions options, id block, NSError **error) {
    __block AspectIdentifier *identifier = nil;
    // 线程安全的执行
    aspect_performLocked(^{
        // 1.判断是否能hook
        if (aspect_isSelectorAllowedAndTrack(self, selector, options, error)) {
            // 2.绑定关联对象AspectsContainer
            AspectsContainer *aspectContainer = aspect_getContainerForObject(self, selector);
            // 3.创建hook方法的描述
            identifier = [AspectIdentifier identifierWithSelector:selector object:self options:options block:block error:error];
            // 4.添加hook的描述到container
            if (identifier) {
                [aspectContainer addAspect:identifier withOptions:options];

                // 5.hook方法
                aspect_prepareClassAndHookSelector(self, selector, error);
            }
        }
    });
    return identifier;
}
```

### 判断selector是否能hook
1. 黑名单(retain, release, autorelease, forwardInvocation:)不能hook
2. dealloc只能在它执行之前添加操作
3. 没实现方法不能hook
4. hook的为对象方法可以hook
5. hook的为class方法
    * 已经hook, 不能再hook
    * super已经hook的话, 不能hook
    * 可以hook
```objc
static BOOL aspect_isSelectorAllowedAndTrack(NSObject *self, SEL selector, AspectOptions options, NSError **error) {
    // 0.保存不能hook的方法 - 黑名单
    static NSSet *disallowedSelectorList;
    static dispatch_once_t pred;
    dispatch_once(&pred, ^{
        disallowedSelectorList = [NSSet setWithObjects:@"retain", @"release", @"autorelease", @"forwardInvocation:", nil];
    });

    // 1.Check against the blacklist.(黑名单)
    NSString *selectorName = NSStringFromSelector(selector);
    if ([disallowedSelectorList containsObject:selectorName]) {
        return NO;
    }

    // 2.Additional checks. - dealloc并且不是它before
    AspectOptions position = options & AspectPositionFilter;
    if ([selectorName isEqualToString:@"dealloc"] && position != AspectPositionBefore) {
        return NO;
    }

    // 3.没实现这func
    if (![self respondsToSelector:selector] && ![self.class instancesRespondToSelector:selector]) {
        return NO;
    }

    // 4.class_isMetaClass 先判断是不是类(self的isa是元类，so self是类，而不是object)。接下来的判断都是判断元类里面能否允许被替换方法
    if (class_isMetaClass(object_getClass(self))) {
        Class klass = [self class];
        NSMutableDictionary *swizzledClassesDict = aspect_getSwizzledClassesDict();
        Class currentClass = [self class];

        // 4.1.已经hook了func
        AspectTracker *tracker = swizzledClassesDict[currentClass];
        if ([tracker subclassHasHookedSelectorName:selectorName]) {
            NSSet *subclassTracker = [tracker subclassTrackersHookingSelectorName:selectorName];
            NSSet *subclassNames = [subclassTracker valueForKey:@"trackedClassName"];
            return NO;
        }

        // 4.2.类层次已经hook了, 如果super hook的话, 报错
        do {
            tracker = swizzledClassesDict[currentClass];
            if ([tracker.selectorNames containsObject:selectorName]) {
                // 当前的class hook - 直接返回
                if (klass == currentClass) {
                    // Already modified and topmost!
                    return YES;
                }
                
                // super已经hook了
                NSString *errorDescription = [NSString stringWithFormat:@"Error: %@ already hooked in %@. A method can only be hooked once per class hierarchy.", selectorName, NSStringFromClass(currentClass)];
                AspectError(AspectErrorSelectorAlreadyHookedInClassHierarchy, errorDescription);
                return NO;
            }
        } while ((currentClass = class_getSuperclass(currentClass)));

        // 4.3.到这说明没hook, 添加hook方法
        // Add the selector as being modified.
        currentClass = klass;
        AspectTracker *subclassTracker = nil;
        do {
            // 4.3.1.获取class的tracker, 没有就创建并保存
            tracker = swizzledClassesDict[currentClass];
            if (!tracker) {
                tracker = [[AspectTracker alloc] initWithTrackedClass:currentClass];
                swizzledClassesDict[(id<NSCopying>)currentClass] = tracker;
            }
            // 4.3.2.有子类的tracker, 添加到tracker
            if (subclassTracker) {
                [tracker addSubclassTracker:subclassTracker hookingSelectorName:selectorName];
            } else {
                // 4.3.3.没有子类的, 添加hook的selector
                [tracker.selectorNames addObject:selectorName];
            }

            // 4.3.4.subclassTracker更新为当前的tracker
            // All superclasses get marked as having a subclass that is modified.
            subclassTracker = tracker;
            // 4.3.5.找super
        }while ((currentClass = class_getSuperclass(currentClass)));
	} else {
		return YES;
	}

    return YES;
}
```

### 辅助方法
```objc
/// 绑定关联对象AspectsContainer
static AspectsContainer *aspect_getContainerForObject(NSObject *self, SEL selector) {
    NSCParameterAssert(self);
    // 1.hook后的方法name
    SEL aliasSelector = aspect_aliasForSelector(selector);
    // 2.给self绑定个关联对象AspectsContainer
    AspectsContainer *aspectContainer = objc_getAssociatedObject(self, aliasSelector);
    if (!aspectContainer) {
        aspectContainer = [AspectsContainer new];
        objc_setAssociatedObject(self, aliasSelector, aspectContainer, OBJC_ASSOCIATION_RETAIN);
    }
    return aspectContainer;
}

/// 根据不同的hook类型添加到对应的array中
- (void)addAspect:(AspectIdentifier *)aspect withOptions:(AspectOptions)options {
    NSParameterAssert(aspect);
    NSUInteger position = options&AspectPositionFilter;
    switch (position) {
        case AspectPositionBefore:  self.beforeAspects  = [(self.beforeAspects ?:@[]) arrayByAddingObject:aspect]; break;
        case AspectPositionInstead: self.insteadAspects = [(self.insteadAspects?:@[]) arrayByAddingObject:aspect]; break;
        case AspectPositionAfter:   self.afterAspects   = [(self.afterAspects  ?:@[]) arrayByAddingObject:aspect]; break;
    }
}
```

### 关于block的签名
```objc
/// block结构体
typedef struct _AspectBlock {
	__unused Class isa;
    // block的类型
	AspectBlockFlags flags;
	__unused int reserved;
	void (__unused *invoke)(struct _AspectBlock *block, ...);
	struct {
		unsigned long int reserved;
		unsigned long int size;
		// requires AspectBlockFlagsHasCopyDisposeHelpers
		void (*copy)(void *dst, const void *src);
		void (*dispose)(const void *);
		// requires AspectBlockFlagsHasSignature
		const char *signature;
		const char *layout;
	} *descriptor;
	// imported variables
} *AspectBlockRef;

+ (instancetype)identifierWithSelector:(SEL)selector object:(id)object options:(AspectOptions)options block:(id)block error:(NSError **)error {
    NSCParameterAssert(block);
    NSCParameterAssert(selector);
    // block的方法签名
    NSMethodSignature *blockSignature = aspect_blockMethodSignature(block, error); // TODO: check signature compatibility, etc.
    // 参数是否对上
    if (!aspect_isCompatibleBlockSignature(blockSignature, object, selector, error)) {
        return nil;
    }

    AspectIdentifier *identifier = nil;
    if (blockSignature) {
        identifier = [AspectIdentifier new];
        identifier.selector = selector;
        identifier.block = block;
        identifier.blockSignature = blockSignature;
        identifier.options = options;
        identifier.object = object; // weak
    }
    return identifier;
}

/// block的方法签名
static NSMethodSignature *aspect_blockMethodSignature(id block, NSError **error) {
    AspectBlockRef layout = (__bridge void *)block;
    // 1.没有签名
	if (!(layout->flags & AspectBlockFlagsHasSignature)) {
        return nil;
    }
    // 2.获取descriptor
	void *desc = layout->descriptor;
    // 3.加上reserved、size的内存, 如果没有copy和dispose就为signature的内存地址
	desc += 2 * sizeof(unsigned long int);
    // 4.有copy和dispose方法, so需要加上个指针的内存, 才是signature的内存地址
	if (layout->flags & AspectBlockFlagsHasCopyDisposeHelpers) {
		desc += 2 * sizeof(void *);
    }
    // 5.内存地址为空, ❌
	if (!desc) {
        return nil;
    }
    // 6.获取签名
	const char *signature = (*(const char **)desc);
	return [NSMethodSignature signatureWithObjCTypes:signature];
}

/// 看看签名是否匹配
static BOOL aspect_isCompatibleBlockSignature(NSMethodSignature *blockSignature, id object, SEL selector, NSError **error) {
    BOOL signaturesMatch = YES;
    NSMethodSignature *methodSignature = [[object class] instanceMethodSignatureForSelector:selector];
    // 1.参数个数不匹配
    if (blockSignature.numberOfArguments > methodSignature.numberOfArguments) {
        signaturesMatch = NO;
    }
    else {
        // 2.多余2个参数
        if (blockSignature.numberOfArguments > 1) {
            
            // 3.前2个参数为self, selector, 看block签名的第2个参数是否为selector
            const char *blockType = [blockSignature getArgumentTypeAtIndex:1];
            if (blockType[0] != '@') {
                signaturesMatch = NO;
            }
        }

        // 4.当前匹配，再看看后面自定义的参数是否匹配
        if (signaturesMatch) {
            // 5.从第3个参数开始, 看看是否匹配
            for (NSUInteger idx = 2; idx < blockSignature.numberOfArguments; idx++) {
                const char *methodType = [methodSignature getArgumentTypeAtIndex:idx];
                const char *blockType = [blockSignature getArgumentTypeAtIndex:idx];
                // Only compare parameter, not the optional type data.
                if (!methodType || !blockType || methodType[0] != blockType[0]) {
                    signaturesMatch = NO; break;
                }
            }
        }
    }

    // 不匹配false
    if (!signaturesMatch) {
        return NO;
    }
    return YES;
}

```

### hook逻辑
```objc
/*
 1.被hook的selector的IMP被替换为：_objc_msgForward/_objc_msgForward_stret,该方法用于触发消息转发
 2.被hook的selector的本来的IMP被保存在aliasSelector中
 */
static void aspect_prepareClassAndHookSelector(NSObject *self, SEL selector, NSError **error) {
    NSCParameterAssert(selector);
    // 1.创建hookClass
    Class klass = aspect_hookClass(self, error);
    // 2.
    Method targetMethod = class_getInstanceMethod(klass, selector);
    IMP targetMethodIMP = method_getImplementation(targetMethod);
    
    // 3.判断func的imp是不是_objc_msgForward
    if (aspect_isMsgForwardIMP(targetMethodIMP)) {
        return;
    }
    
    // 4.方法的type encode
    const char *typeEncoding = method_getTypeEncoding(targetMethod);
    // 5.hook后的方法name
    SEL aliasSelector = aspect_aliasForSelector(selector);
    // 6.没实现hook后的方法
    if (![klass instancesRespondToSelector:aliasSelector]) {
        // 7.aliasSelector的imp为原来方法的imp, 方便到时候还原
        __unused BOOL addedAlias = class_addMethod(klass, aliasSelector, method_getImplementation(targetMethod), typeEncoding);
    }
    
    // 8.- 将selector的imp -> _objc_msgForward, 这样调用它的时候就走消息机制forwardInvocation
    class_replaceMethod(klass, selector, aspect_getMsgForwardIMP(self, selector), typeEncoding);
}

/* 返回hook class
 
 1.已经hook的直接返回
 2.对于meta，kvo的class，直接在自身上进行method swizzling
    * meta: hook的为class
    * KVO: hook的为isa, 即KVO新生成的类
 3.注册一个新的class(类似于KVO) --- className_Aspects_
    * 将它的forwardInvocation方法imp指向__ASPECTS_ARE_BEING_CALLED__
    * isa为className
 */
static Class aspect_hookClass(NSObject *self, NSError **error) {
    NSCParameterAssert(self);
    // 如果self为object的话, class为isa, 如果为class的话, 则为元类
	Class statedClass = self.class;
    // 获取isa
	Class baseClass = object_getClass(self);
	NSString *className = NSStringFromClass(baseClass);

    // 1.Already subclassed - 已经hook了
    // 如果baseClass是MetaClass或者被KVO过的Class，则不必再生成subClass，直接在其自身上进行method swizzling
	if ([className hasSuffix:AspectsSubclassSuffix]) {
		return baseClass;

        // 2.元类, 说明self为class对象，这边hook是self(class)，而不是对象
	}else if (class_isMetaClass(baseClass)) {
        return aspect_swizzleClassInPlace((Class)self);
        // 3.class对象与isa不同, 比如KVO, 这边hook的isa, 即kvo的类
    } else if (statedClass != baseClass) {
        return aspect_swizzleClassInPlace(baseClass);
    }

    // 4.默认情况，动态创建子类
    
    // 4.1.获取子类的class name
	const char *subclassName = [className stringByAppendingString:AspectsSubclassSuffix].UTF8String;
	// 4.2.class name -> Class
    Class subclass = objc_getClass(subclassName);

    // 4.3.class为空，说明没有，则创建
	if (subclass == nil) {
        // 创建subclassName, baseClass为它的isa
		subclass = objc_allocateClassPair(baseClass, subclassName, 0);
        // 4.4.创建失败, failure
		if (!subclass) {
            return nil;
        }

        // 4.5.hook forwardInvocation
		aspect_swizzleForwardInvocation(subclass);
        // 4.6.把subclass的isa指向了statedClass
		aspect_hookedGetClass(subclass, statedClass);
        // 4.7.把subclass的元类的isa，也指向了statedClass
		aspect_hookedGetClass(object_getClass(subclass), statedClass);
        
        // 4.8.注册class
		objc_registerClassPair(subclass);
	}

    // 5.设置self的isa为subclass
	object_setClass(self, subclass);
	return subclass;
}

/*
 将forwardInvocation的imp改为__ASPECTS_ARE_BEING_CALLED__
 而forwardInvocation的imp给了__aspects_forwardInvocation
 */
static NSString *const AspectsForwardInvocationSelectorName = @"__aspects_forwardInvocation:";
static void aspect_swizzleForwardInvocation(Class klass) {
    NSCParameterAssert(klass);
    // 修改forwardInvocation的imp
    IMP originalImplementation = class_replaceMethod(klass, @selector(forwardInvocation:), (IMP)__ASPECTS_ARE_BEING_CALLED__, "v@:@");
    if (originalImplementation) {
        // 添加AspectsForwardInvocationSelectorName方法，imp为原来的forwardInvocation
        // 用于后面还原hook
        class_addMethod(klass, NSSelectorFromString(AspectsForwardInvocationSelectorName), originalImplementation, "v@:@");
    }
}

/// hook后的方法name
static SEL aspect_aliasForSelector(SEL selector) {
    NSCParameterAssert(selector);
	return NSSelectorFromString([AspectsMessagePrefix stringByAppendingFormat:@"_%@", NSStringFromSelector(selector)]);
}
```

### hook后方法执行的逻辑，即走forwardInvocation方法去执行
```objc
// 执行hook后forwardInvocation的imp的逻辑
static void __ASPECTS_ARE_BEING_CALLED__(__unsafe_unretained NSObject *self, SEL selector, NSInvocation *invocation) {
    NSCParameterAssert(self);
    NSCParameterAssert(invocation);
    SEL originalSelector = invocation.selector;
    // 1.hook后的方法
	SEL aliasSelector = aspect_aliasForSelector(invocation.selector);
    // 2.改变selector为hook后的方法
    invocation.selector = aliasSelector;
    // 3.获取self的关联对象
    AspectsContainer *objectContainer = objc_getAssociatedObject(self, aliasSelector);
    // 4.获取class的关联对象, 有hook
    AspectsContainer *classContainer = aspect_getContainerForClass(object_getClass(self), aliasSelector);
    // 5.包装执行invoke的对象
    AspectInfo *info = [[AspectInfo alloc] initWithInstance:self invocation:invocation];
    NSArray *aspectsToRemove = nil;

    // 6.执行 Before hooks.
    aspect_invoke(classContainer.beforeAspects, info);
    aspect_invoke(objectContainer.beforeAspects, info);

    // 7.Instead hooks. 如果有替代method的imp的block，就执行
    BOOL respondsToAlias = YES;
    if (objectContainer.insteadAspects.count || classContainer.insteadAspects.count) {
        aspect_invoke(classContainer.insteadAspects, info);
        aspect_invoke(objectContainer.insteadAspects, info);
    }else { // 执行原来的imp
        // 8.由于isa换成了hook class
        Class klass = object_getClass(invocation.target);
        do {
            // 9.aliasSelector的imp是原始func的，so执行它就是执行原来的
            if ((respondsToAlias = [klass instancesRespondToSelector:aliasSelector])) {
                [invocation invoke];
                break;
            }
        }while (!respondsToAlias && (klass = class_getSuperclass(klass)));
    }

    // 10.After hooks.
    aspect_invoke(classContainer.afterAspects, info);
    aspect_invoke(objectContainer.afterAspects, info);

    // If no hooks are installed, call original implementation (usually to throw an exception)
    // 11.没实现hook后的方法
    if (!respondsToAlias) {
        invocation.selector = originalSelector;
        // 11.1.原始的forwardInvocation方法
        SEL originalForwardInvocationSEL = NSSelectorFromString(AspectsForwardInvocationSelectorName);
        // 11.2.实现了原始的forwardInvocation, 执行
        if ([self respondsToSelector:originalForwardInvocationSEL]) {
            ((void( *)(id, SEL, NSInvocation *))objc_msgSend)(self, originalForwardInvocationSEL, invocation);
        }else {
            // 11.3.没实现就走doesNotRecognizeSelector
            [self doesNotRecognizeSelector:invocation.selector];
        }
    }

    // 12.让需要执行remove hook的执行 
    [aspectsToRemove makeObjectsPerformSelector:@selector(remove)];
}
```

### 移除hook，还原方法实现, 在AspectIdentifier
```objc
- (BOOL)remove {
    return aspect_remove(self, NULL);
}

static BOOL aspect_remove(AspectIdentifier *aspect, NSError **error) {
    __block BOOL success = NO;
    aspect_performLocked(^{
        id self = aspect.object; // strongify
        if (!self) {
            return;
        }
        // 1.获取self的关联对象, 它保存着hook方法的描述AspectIdentifier
        AspectsContainer *aspectContainer = aspect_getContainerForObject(self, aspect.selector);
        // 2.移除hook的描述AspectIdentifier
        success = [aspectContainer removeAspect:aspect];
        
        // 3.还原hook的class，数据清空
        aspect_cleanupHookedClassAndSelector(self, aspect.selector);
        // 4.清空aspect destroy token
        aspect.object = nil;
        aspect.block = nil;
        aspect.selector = NULL;
    });
    return success;
}

/// 清理hook的class, 数据还原、清空
static void aspect_cleanupHookedClassAndSelector(NSObject *self, SEL selector) {
    // 1.获取isa
	Class klass = object_getClass(self);
    // 2.是否为元类
    BOOL isMetaClass = class_isMetaClass(klass);
    // 3.如果是元类, klass -> self, 因为元类hook的也是self, 通过aspect_hookClass得知
    if (isMetaClass) {
        klass = (Class)self;
    }
    
    // 4.获取方法的imp
    Method targetMethod = class_getInstanceMethod(klass, selector);
    IMP targetMethodIMP = method_getImplementation(targetMethod);
    // 5.imp为消息机制
    if (aspect_isMsgForwardIMP(targetMethodIMP)) {
        // Restore the original method implementation.
        const char *typeEncoding = method_getTypeEncoding(targetMethod);
        // 5.1.获取hook方法, 它保存的是原来方法的imp
        SEL aliasSelector = aspect_aliasForSelector(selector);
        Method originalMethod = class_getInstanceMethod(klass, aliasSelector);
        IMP originalIMP = method_getImplementation(originalMethod);

        // 5.2.还原selector的imp
        class_replaceMethod(klass, selector, originalIMP, typeEncoding);
    }

    // 6.销毁selector的跟踪 Deregister global tracked selector
    aspect_deregisterTrackedSelector(self, selector);
    // 7.获取self的关联对象AspectsContainer
    AspectsContainer *container = aspect_getContainerForObject(self, selector);
    // 8.没有aspect, 之前方法已经移除了
    if (!container.hasAspects) {
        // Destroy the container
        // 8.1.销毁self的关联类型AspectsContainer
        aspect_destroyContainerForObject(self, selector);

        // Figure out how the class was modified to undo the changes.
        NSString *className = NSStringFromClass(klass);
        // 8.2.这个为生成新的class，并且isa改为它, 现在还原, 把isa改为原来的
        if ([className hasSuffix:AspectsSubclassSuffix]) {
            Class originalClass = NSClassFromString([className stringByReplacingOccurrencesOfString:AspectsSubclassSuffix withString:@""]);
            object_setClass(self, originalClass);
        }else {
            // 8.3.还原forwardInvocation的imp
            if (isMetaClass) {
                aspect_undoSwizzleClassInPlace((Class)self);
            }else if (self.class != klass) {
            	aspect_undoSwizzleClassInPlace(klass);
            }
        }
    }
}

/// 销毁selector的AspectTracker
static void aspect_deregisterTrackedSelector(id self, SEL selector) {
    // 1.self的isa不是元类 -> return
    if (!class_isMetaClass(object_getClass(self))) return;

    // 2.
    NSMutableDictionary *swizzledClassesDict = aspect_getSwizzledClassesDict();
    NSString *selectorName = NSStringFromSelector(selector);
    Class currentClass = [self class];
    AspectTracker *subclassTracker = nil;
    do {
        // 3.
        AspectTracker *tracker = swizzledClassesDict[currentClass];
        // 4.有sub tracker
        if (subclassTracker) {
            [tracker removeSubclassTracker:subclassTracker hookingSelectorName:selectorName];
        } else {
            // 移除这个selectorName
            [tracker.selectorNames removeObject:selectorName];
        }
        // 5.swizzledClassesDict中移除这个class
        if (tracker.selectorNames.count == 0 && tracker.selectorNamesToSubclassTrackers) {
            [swizzledClassesDict removeObjectForKey:currentClass];
        }
        // 6.它为subclassTracker
        subclassTracker = tracker;
        // 7.继续找super
    }while ((currentClass = class_getSuperclass(currentClass)));
}
```
