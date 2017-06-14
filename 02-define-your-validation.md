# Define Your Validation

定义一个`Validation`子类，你需要定义它的`init()`方法以及`fieldsValidationRules()`方法，以Usage中的代码为例

``` php
<?php

namespace App;


use Xuchen\FormValidation\Validation;

class MyValidation extends Validation
{
    /**
     * 通过ClassName::init()的方式调用一个类的实例化
     * 若使用依赖注入的方式调用则无须定义该方法
     *
     * @param string $className 当前类名
     */
    public static function init($className = __CLASS__)
    {
        return parent::init($className);
    }

    public function test()
    {
        echo 'my validation works';die;
    }

    /**
     * 字段验证规则
     */
    protected function fieldsValidationRules()
    {
        return [
            'real_name' => function() {
                return ['required' => '真实姓名必填'];
            },
            'mobile' => function() {
                return [
                    'required'  => '手机号必填',
                    'mobile'    => '手机号格式不正确',
                ];
            },
            'type' => function() {
                $type = $this->getFormParam('type', 'link', 'strval');
                if (!in_array($type, ['city', 'academy', 'link'])) {
                    $this->_error_msg = '请检查类型';
                    return false;
                }
            }
        ];
    }
}

```

## 实例化

子类的实例化可以通过以下三种方式实现：

1. 使用`new`关键字实例化，不用赘述。
2. 定义子类的`init()`方法（见上面的[例子](#t2)），使用`$newValidation = ClassName::init();`实例化。
3. 使用[Laravel依赖注入](https://laravel.com/docs/5.4/container#introduction)的方式实例化。

> Laravel中推荐使用依赖注入的方式调用Validation。
> 
> 使用`init()`方法实例化返回的对象为单例。

**例：使用`init()`方法实例化MyValidation并进行一次表单验证**

> 使用该方式实例化请确保子类的`init()`方法已按照例子定义

``` php
<?php

// 先定义一个POST路由到控制器的store方法下
public function store(Request $request) {
    $result = MyValidation::init()->setFormParams($request->all())->validateFields(['mobile', 'type']);
    if (!$result) {
        return ['success' => false, 'msg' => MyValidation::init()->getErrorMsg()];
    } else {
        return ['success' => true, 'msg' => ''];
    }
}
```

**例：使用依赖注入实例化`MyValidation`并进行一次表单验证**

``` php
<?php

// 先定义一个POST路由到控制器的store方法下
public function store(Request $request, MyValidation $service) {
    $result = $service->setFormParams($request->all())->validateFields(['mobile', 'type']);
    if (!$result) {
        return ['success' => false, 'msg' => $service->getErrorMsg()];
    } else {
        return ['success' => true, 'msg' => ''];
    }
}
```

## 传递及获取表单参数

### 传递参数

`Validation`类提供了`setFormParams($params)`方法向Validation对象中传递表单的值。该方法接受一个数组为参数，数组格式为`['key' => 'value']`。在Laravel中使用`Request::all()`方法可以获取表单中的所有参数，ThinkPHP中使用`I('post.’)`方法即可。传递的参数的例子在上面[子类的实例化部分](#实例化)已经给出。

### 获取参数

若已经向`Validation`中传递了表单参数，则使用`Validation::getFormParam($key, $default, $trans)`方法可以获取表单参数的值。获取参数的例子在上面的子类定义部分已经给出。该方法主要用于`fieldsValidationRules()`中定义的回调方法里。

参数列表：

**`$key`**: 表单中参数则键值。

**`$default`**: 若表单中该键值不存在，默认填充的值，系统默认为空字符串。

**`$trans`**: 变量类型转换方法，例如传递`'intval'`，则最后返回的值会被转换为整型。

> 实际上获取表单的行为可以在`Validation`内部完成，但是这样做会将`Request`对象注入`Validation`类，导致代码的耦合。因此传递表单参数的行为被设计为使用`Validation::setFormParams()`方法自行完成。Validation类不负责防止SQL注入等，这部分功能由框架完成。

---

[next -> Form Validation](03-form-validation)

author xuchen 2017-06-14