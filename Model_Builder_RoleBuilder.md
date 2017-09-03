## Role builder

The role builder aim to offer low level interface to create **[Role](Model_Role)** instances.

#### Basic usage

The role builder need the **RoleRepository** to be able to manage multiple translations.

```PHP
use Beotie\UserBundle\Model\Builder\RoleBuilder;

$roleBuilder = new RoleBuilder($roleRepository);

$roleBuilder->setLabel('ROLE_USER')
	->setLongLabel('Base role', 'en_en')
	->setLongLabel('Role utilisateur de base', 'fr_fr')
	->setDescription('This role register the user as USER and allow to use base user feature', 'en_en')
	->setDescription('Ce role enregistre l'utilisateur en tant qu\'USER et lui permet d'utiliser les fonctionnalitées de base', 'fr_fr');
	->setLocale('en_en');

$roleBuilder->resetLongLabel()
	->setLongLabel('Base user role', 'en_en');
	->setLongLabel('Role utilisateur de base', 'fr_fr')
	
$role = $roleBuilder->getRole();
$roleBuilder->reset();
```

> The **RoleBuilder** is not a stateless service, so keep in mind to use *reset* between each instance creation.

#### Create your own

The role builder class logic is contained into a **RoleBuilderTrait** that allow horizontal inheritence but childs must extends **Role** due to delegated constructor.

```PHP
use Beotie\UserBundle\Model\Builder\RoleBuilderInterface;
use Beotie\UserBundle\Model\Builder\RoleBuilderTrait;
use Beotie\UserBundle\Model\Role;

class MyRoleBuilder extends Role implements RoleBuilderInterface
{
	use MyRoleBuilder;
	
	// Your code here
}
```

Or simply extends existant one.

```PHP
use Beotie\UserBundle\Model\Builder\RoleBuilder;

class MyRoleBuilder extends RoleBuilder
{
	// Your code here
}
```

#### Common RoleBuilder child

The role builder have **LoggableRoleBuilder** child to allow debbuging logging feature.

```PHP
use Beotie\UserBundle\Model\Builder\LoggableRoleBuilder;
use Beotie\UserBundle\Model\Builder\RoleBuilder;

$roleBuilder = new LoggableRoleBuilder(new RoleBuilder($roleRepository));
```

For easy extension purpose, the role builder also have **EventDrivenRoleBuilder** that allow to attach subscriber and listener to the role builder events.

```PHP
use Beotie\UserBundle\Model\Builder\EventDrivenRoleBuilder;
use Beotie\UserBundle\Model\Builder\RoleBuilder;

$roleBuilder = new EventDrivenRoleBuilder(new RoleBuilder($roleRepository));

$roleBuilder->addListener(EventDrivenRoleBuilder::ON_SET_LABEL, [new MyListener(), 'onSetLabel']);
$roleBuilder->addSubscriber(new MySubscriber());
```

> An instance of `Beotie\UserBundle\Model\Builder\Event\BuilderEvent` is given as argument of the listeners.

| event | event.subject content | event.args | event.builder |
| ----- | --------------------- | ---------- | ------------- | 
| ON\_SET\_LABEL | The label to set | The label as args['label'] | The role builder instance |
| ON\_SET\_LONG\_LABEL | The long label to set | The long label as args['long_label'], The translation locale as args['locale'] | The role builder instance |
| ON\_SET\_DESCRIPTION | The description to set | The description as args['description'], The translation locale as args['locale'] | The role builder instance |
| ON\_SET\_LOCALE | The locale to set | The locale as args['locale'] | The role builder instance |
| ON\_GET\_ROLE | The role to return | none | The role builder instance |
| ON\_RESET | The role role builder instance | none | The role builder instance |
| ON\_RESET\_LABEL | The role role builder instance | none | The role builder instance |
| ON\_RESET\_LONG\_LABEL | The role role builder instance | none | The role builder instance |
| ON\_RESET\_DESCRIPTION | The role role builder instance | none | The role builder instance |
| ON\_RESET\_LABEL | The role role builder instance | none | The role builder instance |
| ON\_RESET\_LOCALE | The role role builder instance | none | The role builder instance |

> The EventDrivenRoleBuilder extends `Symfony\Component\EventDispatcher\EventDispatcher`, so you can use each of it methods.

As these childs take a role builder as constructor inject, it is possible to use both as overlapping.

```PHP
use Beotie\UserBundle\Model\Builder\EventDrivenRoleBuilder;
use Beotie\UserBundle\Model\Builder\LoggableRoleBuilder;
use Beotie\UserBundle\Model\Builder\RoleBuilder;

$roleBuilder = new LoggableRoleBuilder(
	new EventDrivenRoleBuilder(
		new RoleBuilder(
			$roleRepository
		)
	)
);
```
