### 1.**什么是IoC**

IoC是Inversion of Control的简写，也可叫Dependency Injection。是一种设计模式，主要是完成了完成对象的创建和依赖的管理注入等等。

所谓控制反转，就是把原先我们代码里面需要实现的对象创建、依赖的代码，反转给容器来帮忙实现。那么必然的我们需要创建一个容器，同时需要一种描述来让容器知道需要创建的对象与对象的关系。组件之间的依赖关系就是由这个容器在运行期决定，形象的来说，即由容器动态的将某种依赖关系注入到组件之中。

### 2.**注入方式**
**Constructor Injection**（构造器注入）
```xml
<bean id=”GreetingBean” class=”org.me.GreetingBean”>
   <constructor-arg>
     <value>Raj</value>
   </constructor-arg>
</bean>
```

**Setter Injection**（设值注入）
```xml
<bean id=”GreetingBean” class=”org.me.GreetingBean”>
   <property name=”username”>
     <value>Raj</value>
   </property>
</bean>
```

The main difference between Constructor Injection and Setter Injection is that in Constructor Injection, the handing over of the dependencies takes place during instantiation of the dependent object, whereas with Setter Injection, it takes place after the dependent object is instantiated. The Spring Framework favors Setter Injection over Constructor Injection.

### 3.**IoC好处**

组件间的松散耦合，极大的改善了代码的可重用性。

spring的依赖注入机制，可以在运行期为组件配置所需资源，而无需在编写组件代码时就加以指定，从而在相当程度上降低了组件之间的耦合。

易于测试

### 4.**涉及到的注解**

使用 @Repository、@Service、@Controller 和 @Component 将类标识为 Bean

为什么 @Repository 只能标注在 DAO 类上呢？这是因为该注解的作用不只是将类识别为 Bean，同时它还能将所标注的类中抛出的数据访问异常封装为 Spring 的数据访问异常类型。 Spring 本身提供了一个丰富的并且是与具体的数据访问技术无关的数据访问异常结构，用于封装不同的持久层框架抛出的异常，使得异常独立于底层的框架。

@Component、@Service、@Constroller，它们分别用于软件系统的不同层次：
@Component 是一个泛化的概念，仅仅表示一个组件 (Bean) ，可以作用在任何层次。
@Service 通常作用在业务层，但是目前该功能与 @Component 相同。
@Constroller 通常作用在控制层，但是目前该功能与 @Component 相同。

使用 @Resource、@Autowired 和 @Qualifier 指定 Bean 的自动装配策略

@Resource 使用 byName 的方式执行自动封装。@Resource 标注可以作用于带一个参数的 Setter 方法、字段，以及带一个参数的普通方法上。

使用 @Autowired 注解进行装配，只能是根据类型进行匹配。



[http://www.cnblogs.com/xingyukun/archive/2007/10/20/931331.html](http://www.cnblogs.com/xingyukun/archive/2007/10/20/931331.html)

[详解 Spring 3.0 基于 Annotation 的依赖注入实现](http://www.ibm.com/developerworks/cn/opensource/os-cn-spring-iocannt/)
