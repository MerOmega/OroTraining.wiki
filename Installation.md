Uses warp to create the project, after that run the following command to install:
```bash
sudo rm -rf var/cache/prod/ var/cache/dev/ &&
php -dxcache.cacher=0 bin/console oro:install --application-url=http://oro.local --env=prod --user-name=admin --user-email=admin@example.com --user-firstname=John --user-lastname=Doe --user-password=admin --sample-data=y --organization-name="Oro" --language=en --formatting-code=en --timeout=10000 &&
bin/console oro:config:update oro_website.url http://oro.local --env=prod &&
bin/console oro:config:update oro_ui.application_url http://oro.local --env=prod &&
bin/console oro:config:update oro_website.secure_url http://oro.local --env=prod &&
bin/console oro:config:update oro_website.url http://oro.local &&
bin/console oro:config:update oro_ui.application_url http://oro.local &&
bin/console oro:config:update oro_website.secure_url http://oro.local &&
php bin/console oro:user:create --user-name=meromega --user-email=user@admin.com --user-firstname=user --user-lastname=Admin2 --user-password=admintest --user-role=ROLE_ADMINISTRATOR --user-business-unit="Acme, General" &&
bin/console oro:platform:update --env=prod --force --schedule-search-reindexation &&
bin/console oro:message-queue:consume -vvv
```
(You might need to change COMPOSE_PROJECT_NAME in .env to remove uppercase letters)