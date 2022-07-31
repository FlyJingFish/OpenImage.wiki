
使用说明：

1，您需要实现BigImageHelper接口并设置它，它是加载大图的关键
OpenImageConfig.getInstance().setBigImageHelper(new BigImageHelperImpl());

2，如果有需要打开视频请实现VideoFragmentCreate 并继承BaseImageFragment否则动画效果可能不够完善
OpenImageConfig.getInstance().setVideoFragmentCreate(new VideoFragmentCreateImpl());

3，如果有需要定制请实现ImageFragmentCreate 并继承BaseImageFragment否则动画效果可能不够完善
OpenImageConfig.getInstance().setImageFragmentCreate(new ImageFragment());