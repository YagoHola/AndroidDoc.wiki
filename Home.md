# 1.两个重要的库
Android发展到现在，个人觉得RecyclerView应该最重要的一个组件了，Github上也有两个star非常高的库，

一个是处理下拉刷新的：[SmartRefreshLayout](https://github.com/scwang90/SmartRefreshLayout)，

另一个是处理封装view的，也有上拉加载的功能：[BaseRecyclerViewAdapterHelper](https://github.com/CymChad/BaseRecyclerViewAdapterHelper)

通过这两个库基本可以实现页面的基本显示，以及下拉刷新与上拉加载功能，根据需求也可以进行相关的自定义，很通用的库。

# 2.SnapHelper
### 2.1 LinearSnapHelper
保证停止fling时item在中央，显示完整的item。

### 2.2 PagerSnapHelper
这个方法可以使RecyclerView的滚动有Viewpager的效果，很方便。

# 3.LayoutAnimationController
这是一个入场动画，跟滑动的动画是有区别的，只是刚进入页面的动画,

`   int resId = R.anim.grid_layout_animation_from_right;`

   `LayoutAnimationController animation = AnimationUtils.loadLayoutAnimation(getContext(), resId);`

   `mRecyclerView.setLayoutAnimation(animation);`

grid_layout_animation_from_right.xml,

<?xml version="1.0" encoding="utf-8"?>

    android:animation="@anim/item_animation_from_right"

    android:animationOrder="normal"

    android:columnDelay="15%"

    android:direction="top_to_bottom|left_to_right"

    android:rowDelay="15%"

    android:startOffset="700" />

item_animation_from_right.xml

<?xml version="1.0" encoding="utf-8"?>

    android:duration="400">

        android:fromXDelta="100%p"

        android:interpolator="@android:anim/decelerate_interpolator"

        android:toXDelta="0" />

        android:fromAlpha="0.5"

        android:interpolator="@android:anim/accelerate_decelerate_interpolator"

        android:toAlpha="1" />

动画效果可以自定义，效果有限，但某些场景就很容易达到设计的要求。