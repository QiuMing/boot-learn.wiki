## 上手必知

* 首先编写User 、Role实体,增删改成 （mysql、mongo、内存数据库H2、HSQL）
* 继承 WebSecurityConfigurerAdapter，重写 

```
public void configure(AuthenticationManagerBuilder auth) throws  Exception ;
protected void configure(HttpSecurity http) throws Exception;
```

* 编写 Controller ，以及相关的RequestMapping

* 登陆页面面，记得写上method="post"


## 核心类必知必会

* Authentication

## 常用拦截器

## 常用注解
* JSR-250 注解

* @Secured 注解

* 基于表达式(Spring EL)的注解(上面两个是从2.0开始，这个是从3.0开始支持)

## code demo

* 使用 In-Memory Authentication
```
@Autowired
public void configureGlobal(AuthenticationManagerBuilder auth) throws Exception {
	  auth.inMemoryAuthentication().withUser("ram").password("ram123").roles("ADMIN");
} 
```

* 利用@PostConstruct进行DataInit
```
@Service
public class DataInit {

    @Inject
    UserRepository userRepository;

    @PostConstruct
    public void dataInit(){
        User admin = new User();
        admin.setPassword("123456");
        admin.setPhone("admin");
        admin.setRole("admin");
        admin.setUserId(5);
        userRepository.save(admin);

        User user = new User();
        user.setPassword("123456");
        user.setPhone("ming");
        user.setRole("user");
        user.setUserId(6);
        userRepository.save(user);
    }
}
```


