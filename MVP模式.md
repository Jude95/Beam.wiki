# MVP模式
mvp模式将APP的代码分为三层。 

## model - 数据层  
model层主要负责：  
1. 从网络，数据库，文件，传感器，第三方读写数据。  
2. 对外部的数据类型进行解析转换为APP内部数据交由上层处理。  
3. 对数据的临时存储，管理协调上层数据请求。  

## presenter - UI逻辑处理层  
presenter 层主要负责：  
1. 对UI的各种触发事件进行相应处理。转化为数据操作。交由model层处理。  
2. 对model层响应的数据进行消化。修改UI。    

## view - UI显示层  
view 层主要负责：  
1. 在presenter的控制下显示UI。  
2. 将事件交由presenter处理。

如图示，里面的activity，presenter，model均为例子：  
![mvp](https://raw.githubusercontent.com/Jude95/Beam/master/image/mvp.png)

图中的箭头表示通信。通信有同步与异步2中方式。而model层对于数据的处理大部分是耗时操作。  
对于异步通信。主要有回调与订阅2种方式。  

## 示例
### 分包  
![pakeage](https://raw.githubusercontent.com/Jude95/Beam/master/image/mvp_pakage.png)  

### View部分

    @RequiresPresenter(UserLoginPresenter.class)//注入presenter
    public class UserLoginActivity extends BaseActivity<UserLoginPresenter>{
    
        @InjectView(R.id.tilNumber)
        TextInputLayout tilNumber;
        @InjectView(R.id.tilPassword)
        TextInputLayout tilPassword;
        @InjectView(R.id.btnModifyPassword)
        AppCompatButton btnModifyPassword;
        @InjectView(R.id.btnLogin)
        AppCompatButton btnLogin;
        @InjectView(R.id.btnQQ)
        ImageView btnQQ;
        @InjectView(R.id.btnWeiChat)
        ImageView btnWeiChat;
        @InjectView(R.id.btnSina)
        ImageView btnSina;
        @InjectView(R.id.btnRegister)
        AppCompatButton btnRegister;
        @InjectView(R.id.btnBiz)
        AppCompatButton btnBiz;
    
        private String mNumber;
        private String mPassword;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.launch_activity_login2);
            ButterKnife.inject(this);
            //注册监听，将事件交由presenter处理。
            btnRegister.setOnClickListener((View v) -> getPresenter().register());
            btnModifyPassword.setOnClickListener((View v) -> getPresenter().modifyPassword());
            btnLogin.setOnClickListener((View v) -> checkLogin());
            btnQQ.setOnClickListener((View v) -> getPresenter().loginByQQ());
            btnWeiChat.setOnClickListener((View v) -> getPresenter().loginByWeiChat());
            btnSina.setOnClickListener((View v) -> getPresenter().loginBySina());
            btnBiz.setOnClickListener((View v) -> startActivity(new Intent(this, BizLoginActivity.class)));
        }
        //view可以简单进行一些表单验证之类的逻辑
        private void checkLogin() {
            mNumber = tilNumber.getEditText().getText().toString();
            mPassword = tilPassword.getEditText().getText().toString();
            if (mNumber.length() != 11) {
                tilNumber.setError("手机号格式错误");
                return;
            } else {
                tilNumber.setError("");
            }
            if (mPassword.length() < 6 || mPassword.length() > 12) {
                tilPassword.setError("密码应为6-12位");
                return;
            } else {
                tilPassword.setError("");
            }
            getPresenter().login(mNumber, mPassword);
        }

        //下面几个方法是暴露给presenter使用的接口
        public void setPasswordError() {
            tilPassword.setError("密码错误");
        }
    
        public void setNumberError() {
            tilNumber.setError("手机号还没有注册");
        }
    
        public void setNumberAndPassword(String number,String password){
            tilNumber.getEditText().setText(number);
            tilPassword.getEditText().setText(password);
        }
    
    }

### Presenter部分

    public class UserLoginPresenter extends BasePresenter<UserLoginActivity>{
        private static final int REGISTER = 1243;

        //处理登录事件。这里没有逻辑，直接将数据交由AccountModel去处理。接收回调，根据结果修改View
        public void login(String tel,String password){
            getView().showProgress("登录中");
            AccountModel.getInstance().userLogin(tel, password, new StatusCallback() {
    
                @Override
                public void result(int status, String info) {
                    getView().dismissProgress();
                    switch (status) {
                        case 202:
                            getView().setNumberError();
                            break;
                        case 203:
                            getView().setPasswordError();
                            break;
                    }
                }
    
                @Override
                public void success(String info) {
                    getView().finish();
                }
    
    
            });
        }
    
        //暴露接口给View调用。
        public void loginByQQ(){
            //代码省略
        }
    
        public void loginByWeiChat(){

        }
        public void loginBySina(){

        }
    
        public void register(){
            getView().startActivityForResult(new Intent(getView(), UserRegisterActivity.class), REGISTER);
        }
        public void modifyPassword(){
            getView().startActivity(new Intent(getView(), ModifyPasswordActivity.class));
        }
    }

### Model部分

    public class UserModel extends AbsModel {
        public static UserModel getInstance() {
            return getInstance(UserModel.class);
        }
    
        @Override
        protected void onAppCreate(Context ctx) {
            super.onAppCreate(ctx);
        }
        //以下全都是面向上层的接口。这里全都是回调形式的异步返回。
        public void modifyName(String name, StatusCallback callback) {
            //这里是向网络请求数据，并接受返回数据，解析返回上层。这里我在Callback里完成数据解析。让代码更简洁。
            RequestManager.getInstance().post(API.URL.ModifyName, new RequestMap("name", name), callback);
        }
    
        public void modifySign(String sign, StatusCallback callback) {
            RequestManager.getInstance().post(API.URL.ModifySign, new RequestMap("sign", sign), callback);
        }
        public void modifyFace(String small,String large,StatusCallback callback){
            RequestMap params = new RequestMap();
            params.put("small",small);
            params.put("large",large);
            RequestManager.getInstance().post(API.URL.ModifyFace,params,callback);
        }
    
        public void authentication(String name,String idNumber,String path,StatusCallback callback){
            RequestMap params = new RequestMap();
            params.put("real_name",name);
            params.put("id_card",idNumber);
            params.put("img",path);
            RequestManager.getInstance().post(API.URL.Authentication,params,callback);
        }
    
    
        public void getCollection(DataCallback<JobBrief[]> callback){
            RequestManager.getInstance().post(API.URL.GetCollections,null,callback);
        }
    
        public void getAttentionFromMe(DataCallback<PersonBrief[]> callback){
            RequestManager.getInstance().post(API.URL.GetAttentionFromMe,null,callback);
        }
    
        public void getAttentionToMe(DataCallback<PersonBrief[]> callback){
            RequestManager.getInstance().post(API.URL.GetAttentionToMe,null,callback);
        }
    
        public void getJoin(DataCallback<JobBrief[]> callback){
            RequestManager.getInstance().post(API.URL.GetJoin,null,callback);
        }
    
        public void getUserDetail(String id,DataCallback<UserDetail> callback){
            RequestManager.getInstance().post(API.URL.GetUserDetail,new RequestMap("id",id),callback);
        }

    }

MVP将简单的代码分为3部分。在小项目上面确实会显得蛋疼。但对于大型项目。这种让视图，逻辑，数据之间解耦的方式有更多优点。代码易于测试。可复用性高。模块化的代码方便分工开发。也方便后期维护升级。

与常规MVP相比。本框架没有在各层之间使用接口。一个原因是接口使得双向注入极为不便。另一个原因是会很大程度增加文件数量。也增加了修改接口时的工作量。而达到的效果仅仅是有了强制的函数提示。