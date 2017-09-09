# Role Repository

The role repository is in charge of the **[Role](Model_Role)** storage request management. It allow to manage the role instances and the role translations. It aim to protect accidentally request against deleted instances.

#### Basic usage

The role repository allow to retreive **[Role](Model_Role)** instance with a set of *find* methods. Each of these methods disable the deleted instances from the result. If you want to retreive deleted instances, you must use the *withDeleted* method first, that return an instance of **UnsafeRoleRepository**.

```PHP
use Beotie\UserBundle\Model\Repository\RoleRepository;

$roleRepository = $serviceManager->get('beotie_userbundle.role.repository');

$roleRepository->find($roleId);

$roleRepository->findAll();

$roleRepository->findBy(['id' => $roleId], ['id' => 'DESC'], 1, 0);

$roleRepository->findOneBy(['id' => $roleId]);
$role = $roleRepository->findOneBy(['id' => $roleId]);

$translations = $roleRepository->findTranslations($role);

$roleRepository->translate($role, 'longLabel', 'fr_fr', 'Role utilisateur')
    ->translate($role, 'longLabel', 'en_en', 'User role')
    ->translate($role, 'longLabel', 'de_de', 'Benutzer-Rolle');

$roles = $roleRepository->withDeleted()->findAll();
```

> The RoleRepository act as UnsafeRoleRepository decorator. Both have the same methods.
> The UnsafeRoleRepository implements Doctrine\Common\Persistence\ObjectRepository and Beotie\UserBundle\Model\Repository\RoleRepositoryInterface. 
