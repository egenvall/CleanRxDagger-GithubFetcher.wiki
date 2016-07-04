### Depdendency Injection

In our case, we stand with one **Component**, one **Module** and one **Scope**, which we really could have been left out for the purpose of this demo. Lets focus on our **Component** and **Module**

When we talk about Dependency Injection, hereafter **DI** we have to ask three questions

* What object do I want to Inject
* How should this injected object be created
* Where do I want to inject this object

In our case, following the Repository pattern we want to be able to fetch information from GitHub.
This means we will have a **RestDataSource** that we use to make requests, a **Repository** interface that we implement where we keep our available methods and a **GitHubApiService** containing the endpoints to the GitHub API.

In the **Module** we answer point 1 and 2 in our list. What do I want to inject, and how do I create it.
We start out by creating our GitHubApiModule class with the `@Module` annotation.
`@Module
public class GitHubModule{
}`


We want to end up with a **RestDataSource** implementing **Repository** that uses a **GitHubApiService** to connect to the api endpoints, something like this:

`Repository restDataSource(GitHubService service)`

Finally we need a Usecase according to the Clean / MVP Architectural pattern, so we would want a `GetUserRepositories(Repository)`


**Remember our desired flow** 


**Activity** ->**Fragment**  ->_[presenter.getX()]_ **Presenter**  ->_[usecase.execute()]_ **Usecase**  ->_[repository.getX()]_ **Repository**  ->_[service.getX()]_ **REST Service** 

We will go through this more in detail later with RxJava.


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


