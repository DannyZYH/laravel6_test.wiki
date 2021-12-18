入门教程（全文搜索引擎 Elasticsearch 入门教程--阮一峰）：

http://www.ruanyifeng.com/blog/2017/08/elasticsearch.html

laravel使用es教程可参考：

https://www.cnblogs.com/mouseleo/p/14027064.html

laravel安装es拓展：

`composer require basemkhirat/elasticsearch`

发布：

`php artisan vendor:publish –provider=”Basemkhirat\Elasticsearch\ElasticsearchServiceProvider”`

es-php 文档地址：

https://packagist.org/packages/elasticsearch/elasticsearch

中文分词插件ik安装（需要对应es版本）：

进入es容器后执行，安装成功后需要重启es容器

./bin/elasticsearch-plugin install https://github.com/medcl/elasticsearch-analysis-ik/releases/download/v5.5.1/elasticsearch-analysis-ik-5.5.1.zip

使用例子在：

https://github.com/DannyZYH/laravel6_test/blob/dev/app/Http/Controllers/Home/EsController.php