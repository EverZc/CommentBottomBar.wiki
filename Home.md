### ZBottomSheetAdapter解释说明
本适配器的主要功能是用于底部评论弹窗的图片recyclerview的adapter
该adapter有两种ItemViewType（0:添加图片，1:查看图片）

```
//对外暴露的监听方法，具体方法见adapter的holder
public void setOnReleaseImageListener(ZBottomSheetHolder.OnReleaseImageListener onReleaseImageListener) {
        this.onReleaseImageListener = onReleaseImageListener;
    }

public interface OnReleaseImageListener {
    //添加图片的点击事件
    void onAddClick();
    //删除图片的点击事件
    void onDelClick(ImageFile imageFile, int position);
    //已经添加的图片点击事件（常用语在底部评论框中点击已经添加的图片大图显示）
    void onClick(int positon);
}
```
### ZBottomSheetAdapter Holder解释说明
本控件设计之初adapter使用GridLayoutManager  spanCount=3，并且具体某个item采用正方形的设计，故需要在holder中进行特殊处理
处理方式：
构造函数中获取到当前item的宽，在加载图片时使用glide对当前图片加载的宽高进行处理
```
    //获取到当前item的宽，用于将该item设置为正方形
    private int getItemWidth(){
        WindowManager windowManager = (WindowManager) mContext
                .getSystemService(Context.WINDOW_SERVICE);
        return  windowManager.getDefaultDisplay().getWidth();
    }
```
该holder中的监听方法接口内容：
```
    public interface OnReleaseImageListener {
        //添加图片的点击事件
        void onAddClick();
        //删除图片的点击事件
        void onDelClick(ImageFile imageFile, int position);
        //已经添加的图片点击事件（常用语在底部评论框中点击已经添加的图片大图显示）
        void onClick(int positon);
    }

    //当前item加载数据，并且glide对图片样式进行处理
    public void setData(ImageFile imageFile) {
        mImageFile = imageFile;
        Glide.with(mContext)
                .load(imageFile.getPath())
                .diskCacheStrategy(DiskCacheStrategy.RESULT)
                .override(mWidth, mWidth)//这里的单位是px
                .into(mCoverView);
    }
```

### ZBottomDialog解释说明
ZBottomDialog集成了BottomSheetDialog，重写了部分方法。重写方法有2个原因：
1.由于初始化BottomSheetDialog后，在界面上只显示了评论文字，而评论下边的图片内容需要单独上拉才能出现。
2.在下滑了评论以及评论图片后，控件的view隐藏了，但是软键盘没有隐藏，整个dialog没有关闭。
```
public class ZBottomDialog extends BottomSheetDialog {
    private BottomSheetBehavior behavior;

    public ZBottomDialog(@NonNull Context context) {
        super(context, R.style.bottomSheetEdit);
    }

    @Override
    public void setContentView(View view) {
        super.setContentView(view);
        initialize(view);
    }
    private void initialize(final View view) {
        ViewGroup parent = (ViewGroup) view.getParent();
        CoordinatorLayout.LayoutParams params = (CoordinatorLayout.LayoutParams) parent.getLayoutParams();
        behavior = (BottomSheetBehavior) params.getBehavior();
        behavior.setBottomSheetCallback(new BottomSheetBehavior.BottomSheetCallback() {
            @Override
            public void onStateChanged(@NonNull View bottomSheet, int newState) {
                if (newState == BottomSheetBehavior.STATE_HIDDEN) {
                    dismiss();
                }
            }

            @Override
            public void onSlide(@NonNull View bottomSheet, float slideOffset) {
            }
        });
    }
}
```
在构造函数中需要设置当前dialog的style
```
    <style name="bottomSheetEdit" parent="Theme.Design.Light.BottomSheetDialog">
        <item name="android:windowIsFloating">false</item>
        <item name="android:windowSoftInputMode">adjustResize</item>
        <item name="android:statusBarColor">@android:color/transparent</item>
    </style>
```
解决第一个问题：
android:windowIsFloating必须为false android:windowSoftInputMode为adjustResize否则会导致显示不全
解决第二个问题：
setBottomSheetCallback的回调中onStateChanged方法的newState状态为BottomSheetBehavior.STATE_HIDDEN时执行dismiss();