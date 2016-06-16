It's common for one Outpost installation to have several Site classes, each tailored to a specific environment. You might start with a base class:

```php
abstract class Site extends \Outpost\Site {

  protected function hideErrors() {
    error_reporting(0);
    ini_set('display_errors', false);
  }

  protected function showErrors() {
    error_reporting(E_ALL);
    ini_set('display_errors', true);
  }

  # This is the domain for the real site content
  protected function getRealContentDomain() {
    return 'https://cms.example.com/';
  }

  # This domain has fake content for testing
  protected function getFakeContentDomain() {
    return 'https://fake.cms.example.com/';
  }
}
```

With this foundation in place, you can create as many Site subclasses as you need:

```php
class ProductionSite extends Site {

  public function __construct() {
    $this->hideErrors();
  }
  
  # Override the default options for the web client
  protected function getClientOptions() {
    return ['base_url' => $this->getRealContentDomain()];
  }
}
```
```php
class StagingSite extends ProductionSite {

  public function __construct() {
    $this->showErrors();
  }
}
```
```php
class DevelopmentSite extends Site {

  public function __construct() {
    $this->showErrors();
  }

  protected function getClientOptions() {
    return ['base_url' => $this->getFakeContentDomain()];
  }
}
```

You can use the Request object to pick a site based on the requested domain:

```php
switch ($request->getHttpHost()) {
  case 'example.local':
    $site = new DevelopmentSite();
    break;
  case 'staging.example.com':
    $site = new StagingSite();
    break;
  case 'example.com':
  default:
    $site = new ProductionSite();
}

$site->respond($request);
```
