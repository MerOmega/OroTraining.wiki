## Permissions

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

## Roles

Different from a Symfony app which the roles would be in security.yml file, in oro they are handled in the db, so it needs to be created as a normal object.

```php
public function load(ObjectManager $manager): void
    {
        $demo_role = new Role(Role::PREFIX_ROLE . 'DEMO_TEST');
        $demo_role->setLabel('Just a test role');
        $this->addReference('demo_role', $demo_role);
        $manager->persist($demo_role);
        $manager->flush();
        // Rest of the code
    }   
```

## Permissions

the permission are created using the aclManager, which generally takes the sid, oid and maskBuilder. The maskBuilder is used to create the mask for the permission using
a builder pattern so more than one permission can be added to the mask.

> [!NOTE]
> Remember to flush the aclManager after setting the permission.

> [!WARNING]
> To link the role with the entity, that entity needs to be acl protected by annotations or acls.yml
> [ACL Notation](https://doc.oroinc.com/5.1/backend/configuration/annotation/acl/#id1)
> [ACL File](https://doc.oroinc.com/5.1/backend/configuration/yaml/acls/#id1)
> [Protecting entity with ACL](https://doc.oroinc.com/5.1/backend/entities/acls/#coobook-entities-acl-create)

```php
public function load(ObjectManager $manager): void
    {
    /** @var AclManager $aclManager */
        $aclManager = $this->getAclManager();
        $sId        = $aclManager->getSid(Role::PREFIX_ROLE . 'DEMO_TEST');
        $oId        = $aclManager->getOid('entity:Fantasy\Bundle\DemoBundle\Entity\DemoEntity');
        $builder    = $aclManager->getMaskBuilder($oId);
        $mask       = $builder->add('TEST_PERMISSION')->get();

        $aclManager->setPermission($sId, $oId, $mask);

        $aclManager->flush();
}
```

[ACL Manager](https://doc.oroinc.com/5.1/backend/security/acl-manager/)

## Linking Roles and Users

To link a role to a user, the role needs to be retrieved from the database and added to the user. The user also needs to be added to the role.

```php
        $role = $this->manager->getRepository(Role::class)->findOneBy(['role' => $role]);
        $user = $this->manager->getRepository(User::class)->findOneBy(['username' => $username]);
        $role->addUser($user);
        $user->addUserRole($role);
```
