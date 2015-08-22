#BeamAppCompatActivity&BeamFragment
最基本的双向注入Activity与Fragment。其他的均为在此基础上的拓展。   
**需要填上Presenter泛型与Presenter的注解**

    @RequiresPresenter(QuestionPresenter.class)
    public class QuestionActivity extends BeamAppCompatActivity<QuestionPresenter>{
    
    }

##双向注入
在Activity的`onCreate()`一开始便会根据注解所填presenter的类实例化一个Presenter。并将自己注入给presenter。然后保持对presenter的引用。所以可在任意生命周期内使用`getPresenter()`来获取QuestionPresenter的引用。调用presenter的方法。 
##Activity的意外退出
Activity在很多情况下会意外退出。比如反转屏幕，内存不足。这不应该影响Presenter的存在。所以一个静态类PresenterMananger也会报持presenter引用。当Activity意外销毁时。Presenter不会被回收，当Activity被还原时会根据在savedInstanceState中存的PresenterID找到自己对应的presenter。重新绑定。  
而当Activity主动销毁时。PresenterMananger也会释放对presenter的引用。Presenter与Activity都会被回收。

增加一个生命周期，在创建Presenter之前调用。不建议使用。

    public void preCreatePresenter(){
    } 
