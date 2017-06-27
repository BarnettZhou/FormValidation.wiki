# Form Validation

可以通过定义子类的`fieldsValidationRules()`方法实现对字段的验证。`fieldsValidationRules()`方法需要返回一个数组，数组键名为需要验证的表单字段名；数组值为一个回调函数，回调函数中可以编写自定义的验证规则，也可以返回一个数组以使用`Validation`中预定义的验证规则。

## 自定义验证规则

使用自定义的验证规则时，若验证失败，则回调函数返回`false`即可。注意**只有**在返回`false`时表单才会被判断为验证失败。自定义验证规则的定义方法见[Installation&Usage](01-installation&usage)中的`type`验证规则即可。

## Validation类提供的验证方法

使用自带方法验证字段时，返回的数组键值为验证规则，数组值为当发生错误时需要返回的错误信息，例如[Installation&Usage](01-installation&usage)中`mobile`验证规则定义的格式。

**验证方法支持接受参数**，如需要检查字符串是否大于20个字符，可以如此定义：

``` php
<?php

protected function fieldsValidationRules()
{
    return [
        'content' => function() {
            return ['max:20' => '内容不能超过20个字符'];
        },
    ];
}
```

多个参数使用`,`分隔，例如`return ['some-method:param1,param2' => 'some thing went wrong']`

更多的验证方法请见[文档Define-Your-Validation-methods](04-define-your-validation-methods)

## 验证方法

在向`Validation`传递表单参数后，可以调用`Validation::validateFields($fields, $mode)`来进行表单验证。

参数：

**`$fields`** 参数列表，若留空则检查`Validation::fieldsValidationRules()`中定义的所有字段。

**`$mode`** 检查模式，默认为`Validation::MODE_ONLY`，表示根据`$fields`中定义的字段进行检查；`Validation::MODE_EXCEPT`表示检查除了传入的`$fields`外的所有字段。

若表单验证成功则返回`true`，验证失败则返回`false`。具体获取错误信息的方法见[设置及获取错误信息](#设置及获取错误信息)。

## 设置及获取错误信息

在表单验证过程中，若验证失败，可以通过使用`setErrorInfo()`方法给`Validation`的`$_error_code`、`$_error_msg`、`$_error_key`赋值来传递错误信息。例如

``` php
<?php

protected function fieldsValidationRules()
{
    return [
        'real_name' => function() {
            $real_name = $this->getFormParam('real_name', '');
            if (!$real_name) {
                $this->setErrorInfo(900, '真实姓名必填', 'REAL_NAME_REQUIRED');
                // 如下方式也可以达到目的
                // $this->_error_code  = 900;
                // $this->_error_msg   = '真实姓名必填';
                // $this->_error_key   = 'REAL_NAME_REQUIRED';
                return false;
            }
        },
    ];
}
```

`Validation`能够通过以下方法获取错误信息

**`Validation::getErrorInfo()`** 获取完整的错误信息，返回值为一个数组，形如

``` javascript
{
    'code'  : 900,
    'msg'   : '真实姓名必填',
    'key'   : 'REAL_NAME_REQUIRED',
}
```

**`Validation::getErrorCode()`** 返回错误码

**`Validation::getErrorMsg()`** 返回错误信息

**`Validation::getErrorKey()`** 返回错误关键字

---

[next -> Define Your Validate-Mothods](04-define-your-validation-methods)