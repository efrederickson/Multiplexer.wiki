This article explains how to integrate the ReachApp Widget API into your existing Reachability tweaks so that users can "have the best of both worlds". 

Step 1: 
Add the `ReachAppIntegrator.h` file to your code. 

Step 2: 
Create a %group with a subclass of an RAWidget: 
```
%group ReachAppDoesExist

%subclass some_widget : RAWidget
-(NSString*)identifier
{
	return @"some_widget";
}

-(UIView*) view
{
    // Return your custom view for in the reachability area
    // return [[MyReachabilityView alloc] init];
}

-(UIView*) iconForSize:(CGSize)size
{
	UIImage *img = [UIImage imageWithContentsOfFile:@"/Library/PreferenceBundles/my.bundle/icon.png"];
	UIImageView *view = [[UIImageView alloc] initWithFrame:(CGRect){ { 0, 0}, size }];
	view.image = img;
	return view;
}
%end

%end
```

Step 3: In your reachability active/deactive hooks add something like this:
```
IF_REACHAPP return;
```
Before you add/remove your views into the Reachability area. 

Step 4: The constructor. Just add this... 
```
%ctor
{
    CHECK_FOR_REACHAPP;
    IF_REACHAPP {
        %init(ReachAppDoesExist);
        [[%c(RADefaultWidgetSection) sharedDefaultWidgetSection] addWidget:[[%c(some_widget) alloc] init]];
    }
    else {
        %init(actual_hooks);
    }
    ...
}
```