## Role model

The beotie role model allow to affect different capabilities to the user. These roles have all a system label to allow the system to perform role matching, human readable label that is automatically translated to allow administrators to select a role to affect to a user, and a translatable description.

| methods | purpose |
| ------- | ------- |
| getCreationDate() | Return the instance creation date |
| getDeletionDate() | Return the instance deletion date |
| getDescription() | Return the instance translated description |
| getId() | Return the instance id |
| getLabel() | Return the instance label |
| getLastUpdateDate() | Return the instance last update date |
| getLocale() | Return the instance current locale |
| getLongLabel() | Return the instance human readable label |
| setDeletionDate(deletionDate) | Set the deletion date. NULL is allowed to undo a deletion |
| setDescription(description) | Set the description. |
| setLabel(label) | Set the label. |
| setLocale(locale) | Set the locale. |
| setLongLabel(longLabel) | Set the human readable label. |

#### Basic usage

Role class implements delegate construtor design pattern and cannot be instanciated directly.

##### Using top level manager

The better way to create and manage **Role** instance is to use **RoleManager** instance. This manager is dependent of the role factory and repository.

```PHP
use Beotie\UserBundle\Model\Factory\RoleFactory;
use Beotie\UserBundle\Model\Builder\RoleBuilder;
use Beotie\UserBundle\Model\Manager\RoleManager;

$roleBuilder = new RoleBuilder($roleRepository);
$roleFactory = new RoleFactory($roleBuilder);
$roleManager = new RoleManager($roleRepository, $roleFactory);

$role = $roleManager->createRole(
	[
		'label' => 'ROLE_USER',
		'long_label' => 'Base user role',
		'description' => 'This role register the user as USER and allow to use base user feature',
		'locale' => 'en_en'
	]
);

$roleManager->save($role);
$role = $roleManager->findById($role->getId());
$role = $roleManager->findByLabel($role->getLabel());
$roles = $roleManager->findAll();

$roleManager->delete($role->getId());
$role = $roleManager->findDeletedById($role->getId());
$role = $roleManager->findDeletedByLabel($role->getId());
$roles = $roleManager->findAllWithDeleted();
$roleManager->unDelete($role->getId());
```

> The *createRole()* method is used same as the factory *createRole* method.

##### Using role factory

To create a new role instance, a **RoleFactory** should be used. This factory have the abbility to create a **Role** instance based on an option array.

```php
use Beotie\UserBundle\Model\Factory\RoleFactory;
use Beotie\UserBundle\Model\Builder\RoleBuilder;

$roleBuilder = new RoleBuilder($roleRepository);
$roleFactory = new RoleFactory($roleBuilder);
$role = $roleFactory->createRole(
	[
		'label' => 'ROLE_USER',
		'long_label' => 'Base user role',
		'description' => 'This role register the user as USER and allow to use base user feature',
		'locale' => 'en_en'
	]
);
```

> Note it is possible to create multiples translations by giving array as *long_label* and *description*. In this case, the *locale* option became optional.
> 
> ```php
> $role = $roleFactory->createRole(
> 	[
> 		'label' => 'ROLE_USER',
> 		'long_label' => [
> 			'en_en' => 'Base user role'
> 		],
> 		'description' => [
> 			'en_en' => 'This role register the user as USER and allow to use base user feature'
> 		]s
> 	]
> );
> ```

##### Manually create role instance

To create a **Role** instance manually, a **[RoleBuilder](Model_Builder_RoleBuilder)** should be used. This builder need to have the **RoleRepository** service as injection to be abble to create the translations.

```PHP
use Beotie\UserBundle\Model\Builder\RoleBuilder;

$roleBuilder = new RoleBuilder($roleRepository);
$roleBuilder->setLabel('ROLE_USER')
	->setLongLabel('Base user role', 'en_en')
	->setDescription('This role register the user as USER and allow to use base user feature', 'en_en');
	
$role = $roleBuilder->getRole();
```

#### Update tracking

The **Role** instance allow update and creation tracking by using automatic tracking.

```PHP
$role = $roleManager->findById($role->getId());

$role->getCreationDate();
$role->getLastUpdateDate();
```

The **RoleManager** also support version tracking.

```PHP
$role = $roleManager->getVersions($role);
$roleManager->revert($role, 1);
$roleManager->save($role);
```
