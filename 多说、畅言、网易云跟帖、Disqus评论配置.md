Yilia提供```多说``` ```畅言``` ```网易云跟帖``` ```Disqus```四种第三方评论，其设置均在_config.yml里

```
#1、多说
duoshuo: "xxx"

#2、网易云跟帖
wangyiyun: 'xxx'

#3、畅言
changyan_appid: 'xxx'
changyan_conf: 'xxx'

#4、Disqus 在hexo根目录的config里也有disqus_shortname字段，优先使用yilia的
disqus: 'xxx'

```

### 1、我该选哪种？

* 多说 - 最多用户使用的评论，但遗憾2017年6月将暂定服务；不建议新用户使用，但为旧用户保留，也感谢多说一路的陪伴；
* 网易云跟帖 - 网易提供的评论组件，功能比较简单，性能优秀；管理后台在查询上还不算特别智能，但足够普通用户使用；
* 畅言 - 搜狐提供的评论组件，功能丰富，体验优异；但必须进行域名备案。只要域名备过案就可以通过审核，也就是说：可以在其他IDC备案然后解析到Github Page。虽然这样做可能会被注销备案，但却是是可行的。
* Disqus - 国外使用较多的评论组件。万里长城永不倒，一枝红杏出墙来，你懂的。

### 2、配置

以下简单说下配置，注册流程不在文档讨论范围。
您需要从对应的这几个网址里，找到对应的值，填写到yilia的_config.yml文件中。

* 多说 - http://duoshuo.com/settings/privacy/
* 网易云跟帖 - https://manage.gentie.163.com/#/code
* 畅言- http://changyan.kuaizhan.com/install/code/self-adaption
* Disqus - https://[跟注册名称有关].disqus.com/admin/install/subscription/

![](https://cloud.githubusercontent.com/assets/2024949/25113083/e5b65020-2427-11e7-9d7d-dd5df258a043.jpg)
