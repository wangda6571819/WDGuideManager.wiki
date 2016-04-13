Welcome to the WDGuideManager wiki!
非常容易使用只需要
NSMutableArray *paths = [NSMutableArray new];
    
    [paths addObject:[UIImage imageNamed:@"guide_1"]];
    [paths addObject:[UIImage imageNamed:@"guide_2"]];
    [paths addObject:[UIImage imageNamed:@"guide_3"]];
    [paths addObject:[UIImage imageNamed:@"guide_4"]];
    
    [[WDGuideManager shared] showGuideViewWithImages:paths];
    [WDGuideManager shared].delegate = self;
就能轻松的创建引导页了

但是还要书写<WDGuideManagerDelegate> delegate 方法
//点了注册按钮的事件
- (void)wdguideRegisterBtnClick:(UIButton *)btn
//点击登录按钮的事件
- (void)wdguideLoginBtnClick:(UIButton *)btn

