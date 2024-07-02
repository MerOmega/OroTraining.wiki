Modify the PDP of the products to show the inventory status (in stock / out of stock). This new information must be visible just below SKU (same information block).

You need to create a new theme
[How to create a new theme](https://doc.oroinc.com/5.1/frontend/storefront/quick-start/)

Create the following folder structure:
Resources\views\layouts\Theme_name
inside Config the Theme.yml
Inside the Theme the folder you need to overwrite the layout of the product view
[More info](https://doc.oroinc.com/5.1/frontend/storefront/quick-start/#change-existing-pages-structure)

If you want to add custom assets for your theme you need to create a new folder in the public folder
Yourbundle\Resources\views\layouts\Theme_name\config
and an assets.yml file with the following content:
```yml
styles:
    inputs:
        - 'bundles/{shortname}/{theme_name}/scss/styles.scss'
        - 'bundles/{shortname}/{theme_name}/scss/components/product.scss'
    output: css/styles.css
```
Notice this, if your bundle structure is Foo\Bundle\BarBundle, the shortname is "foobar"

[More about this](https://doc.oroinc.com/5.1/frontend/storefront/css/)
