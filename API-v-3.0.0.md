<a name="PasswordValidator"></a>

## PasswordValidator
**Kind**: global class  

* [PasswordValidator](#PasswordValidator)
    * [new PasswordValidator()](#new_PasswordValidator_new)
    * [.validate(pwd, options)](#PasswordValidator+validate) ⇒ <code>boolean</code> \| <code>array</code>
    * [.not()](#PasswordValidator+not)
    * [.has()](#PasswordValidator+has)
    * [.is()](#PasswordValidator+is)
    * [.min(num)](#PasswordValidator+min)
    * [.max(num)](#PasswordValidator+max)
    * [.digits()](#PasswordValidator+digits)
    * [.letters()](#PasswordValidator+letters)
    * [.uppercase()](#PasswordValidator+uppercase)
    * [.lowercase()](#PasswordValidator+lowercase)
    * [.symbols()](#PasswordValidator+symbols)
    * [.spaces()](#PasswordValidator+spaces)
    * [.oneOf(list)](#PasswordValidator+oneOf)

<a name="new_PasswordValidator_new"></a>

### new PasswordValidator()
Creates a password-validator schema

<a name="PasswordValidator+validate"></a>

### passwordValidator.validate(pwd, options) ⇒ <code>boolean</code> \| <code>array</code>
Method to validate the password against schema

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
**Returns**: <code>boolean</code> \| <code>array</code> - Boolean value indicting the validity
          of the password as per schema, if 'options.list'
          is not set. Otherwise, it returns an array of
          property names which failed validations  

| Param | Type | Description |
| --- | --- | --- |
| pwd | <code>string</code> | password to valdiate |
| options | <code>object</code> | optional options to configure validation |
| [options.list] | <code>boolean</code> | asks for a list of validation           failures instead of just true/false |

<a name="PasswordValidator+not"></a>

### passwordValidator.not()
Rule to invert the next applied rules.
All the rules applied after 'not' will have opposite effect,
until 'has' rule is applied

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+has"></a>

### passwordValidator.has()
Rule to invert the effects of 'not'
Apart from that, 'has' is also used
to make the api readable and chainable

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+is"></a>

### passwordValidator.is()
Rule to invert the effects of 'not'
Apart from that, 'is' is also used
to make the api readable and chainable

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+min"></a>

### passwordValidator.min(num)
Rule to specify a minimum length of the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  

| Param | Type | Description |
| --- | --- | --- |
| num | <code>number</code> | minimum length |

<a name="PasswordValidator+max"></a>

### passwordValidator.max(num)
Rule to specify a maximum length of the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  

| Param | Type | Description |
| --- | --- | --- |
| num | <code>number</code> | maximum length |

<a name="PasswordValidator+digits"></a>

### passwordValidator.digits()
Rule to mendate the presense of digits in the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+letters"></a>

### passwordValidator.letters()
Rule to mendate the presense of letters in the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+uppercase"></a>

### passwordValidator.uppercase()
Rule to mendate the presense of uppercase letters in the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+lowercase"></a>

### passwordValidator.lowercase()
Rule to mendate the presense of lowercase letters in the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+symbols"></a>

### passwordValidator.symbols()
Rule to mendate the presense of symbols in the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+spaces"></a>

### passwordValidator.spaces()
Rule to mendate the presense of space in the password
It can be used along with 'not' to not allow spaces
in the password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  
<a name="PasswordValidator+oneOf"></a>

### passwordValidator.oneOf(list)
Rule to whitelist words to be used as password

**Kind**: instance method of <code>[PasswordValidator](#PasswordValidator)</code>  

| Param | Type | Description |
| --- | --- | --- |
| list | <code>array</code> | list of values allowed |

