hexo文章排序代码是写在hexo包hexo-generator-index的代码中，所以无法通过改变主题代码来改变排序置顶。

如果文章需要置顶，可以使用第三方hexo包

```shell
npm uninstall hexo-generator-index --save
npm install hexo-generator-index-pin-top --save
```

然后在md文章中的front-matter块中加入

top: true