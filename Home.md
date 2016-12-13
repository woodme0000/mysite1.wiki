Welcome to the mysite1 wiki!


遇到一个问题，

点击日志详情页
给出报错说 Page not found (404)
Request Method:	GET
Request URL:	http://127.0.0.1:8000/blog/2016/12/10/yaowen3/
Raised by:	blog.views.post_detail


原因：
    #post =get_object_or_404(Post,slug=post,status='published',publish__year=year,publish__month=month,publish__day=day)
    post = get_object_or_404(Post,slug=post,status='published',publish__year=year)

我使用的是mysql数据库，sql不支持现在publish__month=month的使用方法，只能到年

排除的过程：
   先看到报错，然后通过在代码get_object_or_404下面加一个print，断点无法走到print，判断是get_object_or_404的问题
   然后将get_object_or_404换成  Post_objects_filter(Post,pk=1)顺利获取数据库的值
   然后换成 get_object_or_404(Post,pk=1)仍然可以顺利获取，从而确认参数问题
   通过一个个增加参数，最终定位到publish__month=month时，无法找到值