For creating a custom permission a file permissions.yml needs to be created in the Resources/config/oro directory. The file should contain the following code:

```yaml
oro_permissions:
    TEST_PERMISSION:
        label: 'Fantasy Demo Permission'
        description: 'This permission allows the user to access the Fantasy Demo Bundle'
        apply_to_all: false
        group_names: 
            - Demo
        apply_to_entities: 
            -   Fantasy\Bundle\DemoBundle\Entity\DemoEntity

```

And to save the permission in the database, the following command should be executed:

> [!IMPORTANT]
> Before Running the command make sure to clean the cache, as the permissions are cached. Also have in mind that the command
> does NOT remove the permissions that are not in the file. So if there was a mistake and saved, you need to manually delete it by query.

```bash
bin/console security:permission:configuration:load --permissions=<permission1> --permissions=<permission2>
```


[Official Doc](https://doc.oroinc.com/backend/security/permissions/)
