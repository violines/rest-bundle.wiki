# Flexibility and Independence is key
This bundle is designed to make RESTish API developement flexible and independent. All functionality that is provided by symfony (routing, security, etc.) can be used as in any other symfony app. But the http part around your API will be delegated to the bundles.

## Example: Blog List
Lets assume we want to create a blog with a REST API. One of the endpoints will serve a filtered list of posts. How can we approach this? Lets first write a test!
```php
final class BlogControllerTest extends TestCase
{
    public function testShouldList(): void
    {
        $posts = [
            new BlogListItem('Supports Symfony 4.4 + 5', 'LTS support included'),
            new BlogListItem('PHP 7.4 and 8.0', 'Requires at least 7.4.')
        ];

        $controller = new BlogController(new BlockPostRepositoryFake($posts));
        $blogFilter = new BlogFilter('PHP');

        $controllerResult = $controller->list($blogFilter);

        self::assertEquals(
            [new BlogListItem('PHP 7.4 and 8.0', 'Requires at least 7.4.')],
            $controllerResult
        );
    }
}
```

To make the test executable but red, we need a couple of classes
```php
final class BlogController
{
    private $blogPostRepository;

    public function __construct(BlogPostRepository $blogPostRepository)
    {
        $this->blogPostRepository = $blogPostRepository;
    }

    /**
     * @Route("/blog", name="blog")
     * 
     * @return BlogListItem[]
     */
    public function list(BlogFilter $blogFilter = null): array
    {
        return [];
    }
}

final class BlogFilter
{
    public $query;

    public function __construct(string $query)
    {
        $this->query = $query;
    }
}

final class BlogListItem
{
    public $title;

    public $content;

    public function __construct(string $title, string $content)
    {
        $this->title = $title;
        $this->content = $content;
    }
}

interface BlogPostRepository
{
}

final class BlockPostRepositoryFake implements BlogPostRepository
{
    private $posts = [];

    public function __construct(array $posts)
    {
        $this->posts = $posts;
    }
}

```

Now we should get something like this
```sh
▶ bin/phpunit
PHPUnit 8.5.14 by Sebastian Bergmann and contributors.

Testing Project Test Suite
F                                                                   1 / 1 (100%)

Time: 135 ms, Memory: 6.00 MB

There was 1 failure:

1) App\Tests\Controller\BlogControllerTest::testShouldList
Failed asserting that two arrays are equal.
--- Expected
+++ Actual
@@ @@
 Array (
-    0 => App\View\BlogListItem Object (...)
 )

/Users/Schubert/Dev/rest-bundle-blog/tests/Controller/BlogControllerTest.php:28

FAILURES!
Tests: 1, Assertions: 1, Failures: 1.

```

Lets define the interface. We want our interface to do the actual work for us: filter the posts by the BlogFilter, so:
```php
interface BlogPostRepository
{
    /**
     * @return BlogListItem
     */
    public function findPosts(?BlogFilter $filter): array;
}
```

To keep our test working, we need to write a fake for this repository, add this to your test file:
```php
final class BlockPostRepositoryFake implements BlogPostRepository
{
    private $posts = [];

    public function __construct(array $posts)
    {
        $this->posts = $posts;
    }

    public function findPosts(?BlogFilter $blogFilter): array
    {
        $filtered = [];
        foreach ($this->posts as $post) {
            if (strpos($post->title . $post->content, $blogFilter->query) !== false) {
                $filtered[] = $post;
            }
        }

        return $filtered;
    }
}

```

Our test should be still red, now we can implement the controller:
```php
final class BlogController
{
    private $blogPostRepository;

    public function __construct(BlogPostRepository $blogPostRepository)
    {
        $this->blogPostRepository = $blogPostRepository;
    }

    /**
     * @Route("/blog", name="blog")
     * 
     * @return BlogListItem[]
     */
    public function list(BlogFilter $blogFilter = null): array
    {
        return $this->blogPostRepository->findPosts($blogFilter);
    }
}

```

Run the test again:
```sh
▶ bin/phpunit
PHPUnit 8.5.14 by Sebastian Bergmann and contributors.

Testing Project Test Suite
.                                                                   1 / 1 (100%)

Time: 106 ms, Memory: 6.00 MB

OK (1 test, 1 assertion)

```

YAY!!!

Are we done? Almost. We need to help violines/restbundle with an Attribute or Annotation so that it knows how to its work:
```php
#[HttpApi(requestInfoSource: 'query_string')]
final class BlogFilter
{
    public $query;

    public function __construct(string $query)
    {
        $this->query = $query;
    }
}

#[HttpApi]
final class BlogListItem
{
    public $title;

    public $content;

    public function __construct(string $title, string $content)
    {
        $this->title = $title;
        $this->content = $content;
    }
}
```

Now head over to a browser and try it out! (You need to provide an implementation for the interface, otherwise you will get an error from symfony.)

`/blog?query=LTS`
```json
[
  {
    "title": "Supports Symfony 4.4 + 5",
    "content": "LTS support included."
  }
]
```

## Classes represent your request/response body
As a part of your API-definition you will use PHP classes to represent the body of your HTTP requests and responses. Those are often referred to as Command/Read or Data Transfer Objects. Violines\RestBundle does not make any restriction how you user your objects in the context of your application. If you use immutable objects, public properties or setter/getter is up to you. Everything is possible as long as the serializer can work with them. Important is, that you add the `#[HttpApi]` Attribute or `@HttpApi` Annotation. See: [HttpApi](https://github.com/violines/rest-bundle/wiki/HttpApi).

## Transform the request body or query-string into a object
To transform the body (e.g. as json) or query-string of your request into an object declare your class with `#[HttpApi]` as your controller argument. See: [Receive a Request](https://github.com/violines/rest-bundle/wiki/Receive-a-Request).
    
## Transform a object into a response
If your controller returns an instance of class with `#[HttpApi]` (or an array of this) a Symfony response will be created for you. See: [Return a Response](https://github.com/violines/rest-bundle/wiki/Return-a-Response).

## Define the content types
The consumer of your api will need to send content relevant HTTP headers to help Violines\RestBundle to determine the correct de-/serializer type for your request. See: [Content Negotiation](https://github.com/violines/rest-bundle/wiki/Content-Negotiation).

## Configuration
You can configure defaults and format handling for Content Negotiation. [Configuration](https://github.com/violines/rest-bundle/wiki/Configuration).

## Error Handling
Violines\RestBundle ships with build in error handlers for validation and to verify headers. Additionally you can also throw own HTTP exceptions by implementing an interface and they will get transformed into the requested format. See: [Error Handling](https://github.com/violines/rest-bundle/wiki/Error-Handling).