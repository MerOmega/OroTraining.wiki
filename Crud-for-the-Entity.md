Create CRUD for the entity you created in Task 4 and 5, remember to update the DependencyInjection and Extension files to load the new entity
to inject the container, there is no autowiring in Oro

[How to create a CRUD](https://doc.oroinc.com/5.1/backend/entities/crud/#dev-cookbook-framework-create-simple-crud)

You will also need to create a datagrid

[How to create a datagrid](https://doc.oroinc.com/5.1/backend/entities/data-grids/#complete-datagrid-configuration)

Important to add extended_entity if not displaying info or not working
```yml
datagrids:
    acme-demo-question-grid-base:
        extended_entity_name: Acme\Bundle\DemoBundle\Entity\Question
        source:
            type: orm
```
