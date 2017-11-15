# \Dida\Util 包

`Dida\Util`是一些常用的工具类和工具函数。它是 [宙品科技](http://zeupin.com) 开源的 [Dida框架](http://dida.zeupin.com) 的一个功能组件。

## ArrayPlus 类
和数组相关的一些增强功能。因为 PHP 不准把类名命名为 Array，所以只能把类名叫 ArrayPlus。

### assocBy()   --把一个给出的二维数组，按照指定的键值重建关联。

```php
public static function assocBy(array &$array, $keyN)
```

### groupBy()   --把一个给出的二维数组，按照指定的键值做分组处理。

```php
public static function groupBy(array &$array, $keyN)
```

## FileSystem 类
和文件系统相关的一些增强功能。

### getFiles()   --获取指定目录下的所有指定文件。

```php
public static function getFiles($dir, $extensions = null, $ignores = null)
```
| 参数 |	类型 | 说明
|---|---|---
| $dir| string | 指定目录名。
| $extensions| string/array | 指定文件名的后缀。如需匹配多个后缀名，后缀名之间可用逗号分隔，或者直接用个数组。如果为null，表示所有文件。
| $ignores | string/array | 指定需要忽略的文件名全称。如需忽略多个文件，文件名之间可用逗号分隔，或者直接用个数组。如果为null，表示不过滤。

**返回值**

| 类型 | 说明
|---|---
| array | 满足条件的文件列表。

## String 类
和字符串相关的一些增强功能。

### matchPrefix()   --检查一个字符串是否是以指定的前缀开头。

```php
public static function matchPrefix($str, $prefixes)
```

参数 $prefixes 可以是：
* 一个字符串。
* 一个字符串数组。

**返回值**   boolean。

### matchSuffix()   --检查一个字符串是否是以指定的后缀结尾。

```php
public static function matchSuffix($str, $suffixes)
```

参数 $suffixes 可以是：
* 一个字符串。
* 一个字符串数组。

**返回值**   boolean。