# IE7 float bug

标签（空格分隔）： ie7

---

```
<div class="project-list">
    <div class="project-item">
        <img src="/public/image/tmp-image-1.jpg" alt=""/>
        <p class="img-title">合作管理学博士(IDMgt)</p>
    </div>
   
    <!-- project-item -->
    <div class="project-item">
        <img src="/public/image/tmp-image-1.jpg" alt=""/>
        <p class="img-title">合作管理学博士(IDMgt)</p>
    </div>
    <!-- End project-item -->

    <!-- project-item -->
    <div class="project-item">
        <img src="/public/image/tmp-image-1.jpg" alt=""/>
        <p class="img-title">合作管理学博士(IDMgt)</p>
    </div>
    <!-- End project-item -->

    <!-- project-item -->
    <div class="project-item">
        <img src="/public/image/tmp-image-1.jpg" alt=""/>
        <p class="img-title">合作管理学博士(IDMgt)</p>
    </div>
    <!-- End project-item -->

    <div class="clearfix"></div>
	</div>
                
	<style>
  		.project-list {
			width: 930px;
		}

	.project-list .project-item {
    	margin: 0 40px 25px 0;
    	float: left;
    	position: relative;
	}
 	</style>
 
```

![image](http://www.noinlj.com/image/QQ20141211-1.png)

* 解决方案
```
.project-list {
    width: 930px;
}

.project-list .project-item {
    width: 270px;
    height: 190px; //添加了一个默认高度
    margin: 0 40px 25px 0;
    float: left;
}
```
![image](http://www.noinlj.com/image/QQ20141211-2.png)