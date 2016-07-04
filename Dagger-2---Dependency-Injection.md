### Dependency Injection

In our case, we stand with one **Component**, one **Module** and one **Scope**, which we really could have been left out for the purpose of this demo. Lets focus on our **Component** and **Module**

When we talk about Dependency Injection, hereafter **DI** we have to ask three questions

* What object do I want to Inject
* How should this injected object be created
* Where do I want to inject this object

In our case, following the Repository pattern we want to be able to fetch information from GitHub.
This means we will have a **RestDataSource** that we use to make requests, a **Repository** interface that we implement where we keep our available methods and a **GitHubApiService** containing the endpoints to the GitHub API.

In the **Module** we answer point 1 and 2 in our list. What do I want to inject, and how do I create it.
We start out by creating our GitHubApiModule class with the `@Module` annotation.
Edit: Actually the Component answers what to inject, but we can still use the thought to come up with the objects for the module
`@Module
public class GitHubModule{
}`


We want to end up with a **RestDataSource** implementing **Repository** that uses a **GitHubApiService** to connect to the api endpoints, something like this:

`Repository restDataSource(GitHubService service)`

Finally we need a Usecase according to the Clean / MVP Architectural pattern, so we would want a `GetUserRepositories(Repository)`


**Remember our desired flow** 


**Activity** ->**Fragment**  ->_[presenter.getX()]_ **Presenter**  ->_[usecase.execute()]_ **Usecase**  ->_[repository.getX()]_ **Repository**  ->_[service.getX()]_ **REST Service** 

We will go through this more in detail later with RxJava.
***
###The Module

In Dagger2, we annotate the objects we want to provide with `@Provides` and generally name the method `provideSomething()`

Our **GitHubApiService** is what will connect to the REST Api, and since we decided to use Retrofit for this project our service will then need a retrofit instance to work.

So, we need to `@Provides` an instance of retrofit and we need to `@Provides` our GitHubApiService 
The `@Singleton`is basically a scope that says, create only one instance of this object across the application. If this object is needed elsewhere, supply the already created object.


    @Provides
    @Singleton
    GitHubApiService provideApiService(Retrofit retrofit){
 
        return retrofit.create(GitHubApiService.class);
    }

Next, we need to `@Provides`our retrofit and decide how it shall be created, lets give it a try:

    @Singleton
    @Provides
    Retrofit provideRetrofit(){
        HttpLoggingInterceptor interceptor = new HttpLoggingInterceptor();
        interceptor.setLevel(HttpLoggingInterceptor.Level.BODY);
        OkHttpClient client = new OkHttpClient.Builder().addInterceptor(interceptor).build();
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl("https://api.github.com/")
                .client(client)
                .addConverterFactory(GsonConverterFactory.create())
                .addCallAdapterFactory(RxJavaCallAdapterFactory.create())
                .build();
        return retrofit;
    }


The first three lines within our method creates our interceptor that we use to log all the requests made to the service for easy debug. We then continue to implement our `provideRetrofit()` by answering question 2 from earlier, how it shall be created which I think explains itself in this case. We simply tell the retrofit builder to add a baseurl, the OkHttpClient with interceptor we just created and adding our Gson converter and RxJava Adapter and return the instance of retrofit.


**Exciting Times!**

We now have the base to create the rest of our objects that we need to successfully implement our application, namely:

    @Provides @Singleton
    public Repository provideRestDataSource(GitHubApiService service){
        return new RestDataSource(service);
    }


    @Provides
    GetUserRepositoriesUsecase provideGetUserRepositoriesUsecase (Repository repository) {
        return new GetUserRepositoriesUsecase(repository);
    }


Notice how these objects takes other objects we `@Provides`like the GitHubApiService and Repository, by dealing with this through **DI** we are now assured that every time we use a **GetUserRepositoriesUsecase** for example, Dagger2 will try to provide the parameters through already injected objects, or create new objects.

As a result you **won't** have to `GetUserRepositoresUsecase usecase = new GetUserRepositoriesUsecase(getRepository)`

but rather it will look like

    GetUserRepositoresUsecase usecase

which preferably will be injected through a constructor where it will be used.


    @Inject
    public RepositoryPresenter(GetUserRepositoriesUsecase repositoryUsecase) {
        this.getUserRepositoriesUsecase = repositoryUsecase;
    }


***
### The Component

In the **Component** we answer question three in our list: Where do I want to inject my objects?
The component is an interface that decides where we can inject, and we also need to "display" what we can inject from our **Module**

    @Singleton
    @Component(
            modules = {
                    GitHubModule.class
            }
    )

We annotate our Component Interface with `@Component` and eventually a Scope, `@Singleton`in our case.
We need to specify what **modules** this component will inject from, basically you will get access to inject the objects that you have created in the modules that you type here, you can combine them like

    modules = {Module1.class, Module2.class, ...}

A component can also have a **dependency** on another component which looks like

     @Component(dependencies = {ExComponent.class}, modules = {Module1.class, Module2.class}

This tells Dagger that whatever you are about to inject depends on objects that are created by modules in the other component, and we need them. Don't quote me on this as I'm still learning, but thats how I would explain it in a simple way, there are tons of good reads about it.

Our Component now looks like this:

    @Singleton
    @Component(
           modules = {
                    GitHubModule.class
           }
    )
    public interface GitHubComponent {
    }

and we now need to answer question 3, what do we inject and where?

We already know what we want to inject from the Module, namely a 

    Repository

    GetUserRepositoriesUseCase

and we want to be able inject into our Application and our Fragment


    @Singleton
    @Component(
        modules = {
                GitHubModule.class
        }
    )
    public interface GitHubComponent {

        //WHERE do we want to inject?
        void inject(GitHubApplication gitHubApplication);
        void inject(RepositoryFragment repositoryFragment);

        //WHAT do we want to inject? We need to expose our objects from the module
        GetUserRepositoriesUsecase getUserRepositoriesUsecase();
        GitHubApplication application();
        Repository repository();


    }

We can name these anything, like `Repository thisIsRepositroyy()` if we want, but let's keep it clean.
The `Application application()` provides an instance of the application should we need it at some point.

***
###Field Injection VS Constructor Injection

Coming soon :)







