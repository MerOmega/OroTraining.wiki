Creating a command is as straightforward as creating one in Symony, just make sure to create command.yml file in the Resources/config directory. The file should contain the following code:

```yaml
services:
    _defaults:
        public: false

    Fantasy\Bundle\DemoBundle\Command\RelateUserRoleCommand:
        arguments:
            - '@doctrine.orm.entity_manager'
        tags:
            - { name: console.command }
```

[How to create a command](https://symfony.com/doc/current/console.html)
