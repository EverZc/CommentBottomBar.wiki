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

