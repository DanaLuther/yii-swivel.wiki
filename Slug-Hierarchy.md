##What You Need to Know About _Swivel_ Feature Slugs

Features use a simple naming system, with a dot hierarchy of inheritance. So, if you have a feature and two different subsets of it, you need to be sure you're assigning all your buckets to the parent feature, as well as to the child feature, or the access check will fail at the highest level. 

For example, lets use the `SideMenu` feature. If you're looking at releasing a new side menu, and you want to test out `SideMenu.New` to some percentage of your users, you need to ensure that you have created a feature map for EACH of those features, and assigned everyone to `SideMenu`. If the bucket is assigned to `SideMenu.New` but NOT to `SideMenu` it will never be accessible to the bucket. 
**NOTE:** This is a good way to turn all sub-sets of features off at the highest level should you need to. Simply remove the bucket assignments from the top level slug term.

So, if I want to try out my `SideMenu.New` feature, my database should look like:
```
    | slug         | buckets             |
    | ------------ | ------------------- |
    | SideMenu     | 1,2,3,4,5,6,7,8,9,10|
    | SideMenu.New | 1,2,3,4,5           |
```
Now, 50% of my users will be able to see the new side menu when they come to the site. 

If I neglected to add the `SideMenu` entry, no one would have access.  That said, if I ONLY have one `SideMenu` option, I don't necessarily need to use the .New, I could just assign buckets 1,2,3,4,5 to `SideMenu` and check just that.
```
    | slug         | buckets             |
    | ------------ | ------------------- |
    | SideMenu     | 1,2,3,4,5           |
```

But, if I have two different options that I want to check, I will need to use both:
```
    | slug         | buckets             |
    | ------------ | ------------------- |
    | SideMenu     | 1,2,3,4,5,6,7,8,9,10|  <-- 60% of people will have the normal 
    | SideMenu.A   | 1,2                 |  <-- 20% of people will have new option A
    | SideMenu.B   | 3,4                 |  <-- 20% of people will have new option B
```
Technically, in the above example, you could just assign 1,2,3,4 into SideMenu, but if you decide to add more options, and forget to add the other buckets to the parent level feature, they won't work.
```
    | slug         | buckets             |
    | ------------ | ------------------- |
    | SideMenu     | 1,2,3,4             |  <--- 5,6 not included for the parent feature
    | SideMenu.A   | 1,2                 |  
    | SideMenu.B   | 3,4                 |  
    | SideMenu.C   | 5,6                 |  <--- NO GOOD! These people will not have C
```