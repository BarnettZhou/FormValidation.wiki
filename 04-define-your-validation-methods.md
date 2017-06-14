# Define Your Validation methods

## Validation类自带的验证方法

在文档的开始，先明确一下`Validation`类自带的验证方法

|方法名|说明|
|---|---|
|`required`|该字段不能为空|
|`mobile`|该字段需符合手机号格式|
|`max\|$length`|字符串的最大长度，使用`strlen()`函数检查，不适用于中文|
|`min\|$length`|字符串的最小长度，使用`strlen()`函数检查，不适用于中文|
|`maxzh\|$length`|字符串的最大长度，使用`mb_strlen()`函数检查，适用于中文|
|`minzh\|$length`|字符串的最小长度，使用`mb_strlen()`函数检查，适用于中文|
|`email`|是否符合email格式|
