Lets assume we want to create a blog with a REST API. One of the endpoints will serve a filtered list of posts. How can we approach this?

Lets create a symfony project:

```composer create-project symfony/skeleton rest-blog```


Lets see if it works:

```cd rest-blog/public```

```php -S localhost:8080```


Lets install needed dependencies:

```cd ..```

```composer req test --dev```

```composer req violines/rest-bundle serializer-pack```


 And now: lets write a test!

```php
final class BlogControllerTest extends TestCase
{
    public function testShouldList(): void
    {
        $posts = [
            new BlogListItem('Supports Symfony 4.4 + 5', 'LTS support included'),
            new BlogListItem('PHP 7.4 and 8.0', 'Requires at least 7.4.')
        ];

        $controller = new BlogController(new BlogPostRepositoryFake($posts));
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
    private BlogPostRepository $blogPostRepository;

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
    public string $query;

    public function __construct(string $query)
    {
        $this->query = $query;
    }

    public static function fromDefaults()
    {
        return new self('');
    }
}

final class BlogListItem
{
    public string $title;

    public string $content;

    public function __construct(string $title, string $content)
    {
        $this->title = $title;
        $this->content = $content;
    }
}

interface BlogPostRepository
{
}

final class BlogPostRepositoryFake implements BlogPostRepository
{
    private array $posts = [];

    public function __construct(array $posts)
    {
        $this->posts = $posts;
    }
}

```

Now we should get something like this:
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

BlogControllerTest.php:28

FAILURES!
Tests: 1, Assertions: 1, Failures: 1.

```

Lets define the interface:
```php
interface BlogPostRepository
{
    /**
     * @return BlogListItem[]
     */
    public function findPosts(BlogFilter $filter): array;
}
```

To keep our test working, we need to write a fake for this interface, lets add this to our test file:
```php
final class BlogPostRepositoryFake implements BlogPostRepository
{
    private array $posts = [];

    public function __construct(array $posts)
    {
        $this->posts = $posts;
    }

    /**
     * @return BlogListItem[]
     */
    public function findPosts(BlogFilter $blogFilter): array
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

Our test should still be red and we can implement the controller:
```php
final class BlogController
{
    private BlogPostRepository $blogPostRepository;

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
        $blogFilter ??= BlogFilter::fromDefaults();

        return $this->blogPostRepository->findPosts($blogFilter);
    }
}

```

Lets run the test again:
```sh
▶ bin/phpunit
PHPUnit 8.5.14 by Sebastian Bergmann and contributors.

Testing Project Test Suite
.                                                                   1 / 1 (100%)

Time: 106 ms, Memory: 6.00 MB

OK (1 test, 1 assertion)

```

YAY!!!

Are we done? Almost. We need to help violines/rest-bundle with an Attribute or Annotation so that it knows how to it's work:
```php
#[HttpApi(requestInfoSource: 'query_string')]
final class BlogFilter
{
    public string $query;

    public function __construct(string $query)
    {
        $this->query = $query;
    }
}

#[HttpApi]
final class BlogListItem
{
    public string $title;

    public string $content;

    public function __construct(string $title, string $content)
    {
        $this->title = $title;
        $this->content = $content;
    }
}
```
> violines/rest-bundle requires the `#[HttpApi]` Attribute or `@HttpApi` Annotation. For more details check: [HttpApi](https://github.com/violines/rest-bundle/wiki/HttpApi)


Now lets head over to a tool that sends an empty `Accept` header or `application/json` and try it out! (We will need to provide an implementation for the interface(see further below), otherwise we'll get an error.)

`/blog?query=LTS`
```json
[
  {
    "title": "Supports Symfony 4.4 + 5",
    "content": "LTS support included."
  }
]
```

Congrats! You have created your first API endpoint with violines/rest-bundle.

Now change the `Accept` header or `application/xml` and try again:
`/blog?query=LTS`
```xml
<?xml version="1.0"?>
<response>
  <item key="0">
    <title>Supports Symfony 4.4 + 5</title>
    <content>LTS support included</content>
  </item>
</response>
```

A repository implementation can look like this:
```php
final class BlogPostMemoryRepository implements BlogPostRepository
{
    /**
     * @return BlogListItem[]
     */
    public function findPosts(BlogFilter $blogFilter): array
    {
        $posts = [
            new BlogListItem('Supports Symfony 4.4 + 5', 'LTS support included'),
            new BlogListItem('PHP 7.4 and 8.0', 'Requires at least 7.4.')
        ];

        $filtered = [];
        foreach ($posts as $post) {
            if ('' === $blogFilter->query || strpos($post->title . $post->content, $blogFilter->query) !== false) {
                $filtered[] = $post;
            }
        }

        return $filtered;
    }
}

```

## How does this work?
When you declare `BlogFilter` as a controller argument, violines/rest-bundle knows from it's attribute that it needs to read from the query string. It is also possible to resolve the content body of a POST or PUT request this way. For more see: [Receive a Request](https://github.com/violines/rest-bundle/wiki/Receive-a-Request).

And as you returned also an object with the `HttpApi` Attribute, violines/rest-bundle knows that you want it to transform this into a response. Check: [Return a Response](https://github.com/violines/rest-bundle/wiki/Return-a-Response).

violones/rest-bundle implements a technique called `content negotation` to determine the right content-type. More: [Content Negotiation](https://github.com/violines/rest-bundle/wiki/Content-Negotiation).

## Configuration
Create a file config/packages/violines_rest.yaml (or your prefered configuration format):
```yaml
violines_rest:
    serialize:
        formats:
            json:
                - 'application/json'
            xml:
                - 'application/xml'
                - 'text/html'
        format_default: 'application/json'
```
> You can define, which `formats` (mimetypes) map to which serializer result (currently json or xml are supported) and you can also specify, to which format wildcard Accept-Header entries like `*/*` or `application/*` should resolve with `format_default`.

## Error Handling
Violines\RestBundle ships with build in error handlers for validation and to verify headers. Additionally you can also throw own HTTP exceptions by implementing an interface and they will get transformed into the requested format. See: [Error Handling](https://github.com/violines/rest-bundle/wiki/Error-Handling).