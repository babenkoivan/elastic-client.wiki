This section covers an example of how to send signed requests to AWS Elasticsearch.

* Install [AWS client handler](https://github.com/renoki-co/aws-elastic-client):

```bash
composer require renoki-co/aws-elastic-client
```

* Add AWS credentials to the `elastic.client.php` config file:

```php
return [
    'default' => env('ELASTIC_CONNECTION', 'default'),
    'connections' => [
        'default' => [
            'hosts' => [
                env('ELASTIC_HOST', 'localhost:9200'),
            ],
            'credentials' => [
                'aws_access_key_id' => env('AWS_ACCESS_KEY_ID'),
                'aws_secret_access_key' => env('AWS_SECRET_ACCESS_KEY'),
                'aws_region' => env('AWS_DEFAULT_REGION'),
                'aws_session_token' => env('AWS_SESSION_TOKEN'), // optional
            ],
        ],
    ],
];
```

* Create a new `ClientBuilder` that implements `Elastic\Client\ClientBuilderInterface` interface:


```php
use RenokiCo\AwsElasticHandler\AwsHandler;

class MyClientBuilder extends ClientBuilder
{
    public function connection(string $name): Client
    {
        if (isset($this->cache[$name])) {
            return $this->cache[$name];
        }

        $config = config('elastic.client.connections.' . $name);

        if (!is_array($config)) {
            throw new ErrorException(sprintf(
                'Configuration for connection %s is invalid or missing.',
                $name
            ));
        }

        $awsHandler = new AwsHandler(array_merge($config['credentials'], ['enabled' => true]));

        $client = BaseClientBuilder::create()
            ->setHosts($config['hosts'])
            ->setHandler($awsHandler)
            ->build();

        $this->cache[$name] = $client;

        return $client;
    }
}
``` 

