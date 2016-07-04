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

