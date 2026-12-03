# SurfacePHP Device

An optional MIT-licensed Composer plugin for basic native runtime information.
It does not request hardware identifiers or operating-system permissions.

```php
use Surface\Device\Device;

$info = Device::info();
```

The result contains `platform`, `architecture` and `family`.
The SurfacePHP host and a matching prebuilt native plugin library are
required when running the application. SurfacePHP packaging discovers the
plugin through Composer's installed metadata.
