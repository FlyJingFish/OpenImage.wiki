图片视频浏览器    
属于你的图片浏览器，完美的过渡动画，同样支持视频，我写出来一个视频使用Demo，本库本身不带这个功能，
您可以自定义加载图片的内核，例如Glide，Picasso....我写了这两种Demo供大家参考，本库侵入性低

第一步. 根目录build.gradle 

allprojects { 
第一步. 根目录build.gradle 

allprojects { 
    repositories { 
      ... 
      maven { url 'https://jitpack.io'
    }
} 

第二步. 需要引用的build.gradle

dependencies {
    implementation 'com.github.FlyJingFish:FormatTextViewLib:v1.4'
}    repositories { 
      ... 
      maven { url 'https://jitpack.io'
    }
} 

第二步. 需要引用的build.gradle

dependencies {
    implementation 'com.github.FlyJingFish:FormatTextViewLib:v1.4'
}

使用说明：

1，您需要实现BigImageHelper接口并设置它，它是加载大图的关键
OpenImageConfig.getInstance().setBigImageHelper(new BigImageHelperImpl());

2，如果有需要打开视频请实现VideoFragmentCreate 并继承BaseImageFragment否则动画效果可能不够完善
OpenImageConfig.getInstance().setVideoFragmentCreate(new VideoFragmentCreateImpl());

3，如果有需要定制请实现ImageFragmentCreate 并继承BaseImageFragment否则动画效果可能不够完善
OpenImageConfig.getInstance().setImageFragmentCreate(new ImageFragment());

4，打开图片时
OpenImage.with(RecyclerViewActivity.this).setClickRecyclerView(binding.rv.rv,new SourceImageViewIdGet() {
                    @Override
                    public int getImageViewId(OpenImageUrl data, int position) {
                        return R.id.iv_image;
                    }
                })
                        .setSrcImageViewScaleType(ImageView.ScaleType.CENTER_CROP,true)
                        .setImageUrlList(datas).setImageDiskMode(MyImageLoader.imageDiskMode)
                        .setItemLoadHelper(new ItemLoadHelper() {
                            @Override
                            public void loadImage(Context context, OpenImageUrl openImageUrl, String imageUrl, ImageView imageView, int overrideWidth, int overrideHeight, OnLoadCoverImageListener onLoadCoverImageListener) {

                                MyImageLoader.getInstance().load(imageView, imageUrl,overrideWidth,overrideHeight, R.mipmap.img_load_placeholder, R.mipmap.img_load_placeholder, new MyImageLoader.OnImageLoadListener() {
                                    @Override
                                    public void onSuccess() {
                                        onLoadCoverImageListener.onLoadImageSuccess();
                                    }

                                    @Override
                                    public void onFailed() {
                                        onLoadCoverImageListener.onLoadImageFailed();
                                    }
                                });
                            }
                        })
                        .setOpenImageStyle(R.style.DefaultPhotosTheme)
                        .setClickPosition(position).show();