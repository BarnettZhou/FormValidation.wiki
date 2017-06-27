# Define Your Validation methods

## Validation类自带的验证方法

在文档的开始，先明确一下`Validation`类自带的所有验证方法，如果想要查看验证方法的更新情况，请查看[版本更新日志](05-update-log)。

该列表会不定时更新。

|方法名|说明|
|---|---|
|`required:nullable`|该字段必填，但是如果`nullable=true`，可以传递一个空值，否则该字段不能为`null`|
|`not-zero`|该字段的值不能为0|
|`not-empty`|该字段不能为空，参数使用`empty()`函数返回真则返回错误|
|`mobile`|该字段需符合大陆手机号格式，即13/15/17/18开头的11位数字字符串|
|`max:$length`|字符串的最大长度，使用`strlen()`函数检查，不适用于中文|
|`min:$length`|字符串的最小长度，使用`strlen()`函数检查，不适用于中文|
|`maxzh:$length`|字符串的最大长度，使用`mb_strlen()`函数检查，适用于中文|
|`minzh:$length`|字符串的最小长度，使用`mb_strlen()`函数检查，适用于中文|
|`email`|是否符合email格式|
|`qq`|是否符合QQ格式，即5位以上的数字字符串|
|`bank-account`|是否符合银行卡号格式，即16-19位的数字字符串|

## 定义自己的验证方法

所有form-validation自带的验证方法都存放在`Xuchen\FormValidation\Validation::class`中，需要定义自己的验证方法只需要继承`Validation::class`定义你自己的`Validation`公共类即可。若插件中定义的验证方法不符合你的要求，且你需要该关键字的话，你可以仿照`Validation::class`重写该方法。

### 方法格式

自带的验证方法的基本格式为`field{{ ucfirst($method_name) }}`，即方法名称由`field`加上**首字母大写**的关键词组成，例如`required`在`Validation::class`中的方法名称为`fieldRequired($field)`。`$field`表示该方法对应的字段名称，**该参数必须被定义**。如果遇到多个关键词组成的方法名，例如`bank-account`，则在关键词中加上`-`，对应的验证方法名称为`fieldBankAccount($field)`。

### 参数

正如你在[Validation类自带的验证方法](#Validation类自带的验证方法)中看到的，验证方法支持传入参数，且参数数量是不受限制的。因此当某个方法需要参数时，例如检查字符串长度的方法，定义的方法名称为`fieldMax($field, $length)`，具体例子如下：

``` php
<?php

/**
 * 定义验证方法
 */

class MyValidation extends Xuchen\FormValidation\Validation
{
    protected function fieldsValidationRules()
    {
        return [
            'string' => function () {
                return ['max:20' => '字符串不能超过20个字符'];
            },
        ];
    }

    protected function fieldMax($field, $length)
    {
        $param = $this->getFormParam($field, '');
        if (strlen($param) > $length) {
            return false;
        } else {
            return true;
        }
    }
}
```

``` php
<?php

/**
 * 使用验证方法
 */

class MyController extends Controller
{
    // 在Laravel中使用依赖注入调用即可
    public function index()
    {
        $result = MyValidation::init()->setFormParams($_POST)->validateFields(['string']);
        if ($result === false) {
            echo json_encode(['success' => false, 'msg' => MyVlidation::init()->getErrorMsg()]);
        } else {
            echo json_encode(['success' => true]);
        }
    }
}

```
