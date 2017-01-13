$container property name MUST be equals to to the first word of class name in lower case: ExampleServiceProvider -> example.

    namespace TorrentPier\ServiceProviders;

    use Pimple\Container;
    use Pimple\ServiceProviderInterface;
    use ExampleNamespace\Example;

    /**
     * Class ExampleServiceProvider
     * @package TorrentPier\ServiceProviders
    */
    class ExampleServiceProvider implements ServiceProviderInterface
    {
        /**
         * {@inheritdoc}
         */
        public function register(Container $container)
        {
            $container['example'] = function (Container $container) {
                return new Example();
            };
        }
    }

