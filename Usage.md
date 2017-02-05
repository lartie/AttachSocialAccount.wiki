```php
 $user = User::first();
 
 $vkData = [
     'token' => 'token',
     'uid' => 'user_id',
     'nickname' => 'username',
     'name' => 'first name and last name',
     'email' => 'example@gmail.com',
     'avatar' => 'link_to',
 ];
```

### Creating Social Network
```php
$socialNetwork = SocialNetworks::create([
    'provider' => 'vkontakte', 
    'short_name' => 'vk'
]);
```

### Attach Social Account
```php
$user->attachSocialAccountById($socialNetwork->id, $vkData);
```
or
```php
$user->attachSocialAccountByShortName('vk', $vkData);
```
or
```php
$user->attachSocialAccountByProvider('vkontakte', $vkData);
```

### Detach Social Account
```php
$user->detachSocialAccountById($socialNetwork->id);
```
or
```php
$user->detachSocialAccountByShortName('vk');
```
or
```php
$user->detachSocialAccountByProvider('vkontakte');
```

### Checking

```php
$user->hasSocialAccountById($socialNetwork->id);
```
or
```php
$user->hasSocialAccountByShortName('vk');
```
or
```php
$user->hasSocialAccountByProvider('vkontakte');
```

### Blade Extensions

```php
@providerExists('vkontakte') {
// see detach button, etc..
}

@providerNotExists('vkontakte') {
// see attach button, etc.. 
}
```