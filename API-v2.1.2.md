<a name="PasswordSchema"></a>

## PasswordSchema
**Kind**: global class  

* [PasswordSchema](#PasswordSchema)
    * [new PasswordSchema()](#new_PasswordSchema_new)
    * [.validate(pwd)](#PasswordSchema+validate) ⇒ <code>boolean</code>
    * [.not()](#PasswordSchema+not)
    * [.has()](#PasswordSchema+has)
    * [.isMin(num)](#PasswordSchema+isMin)
    * [.isMax(num)](#PasswordSchema+isMax)
    * [.digits()](#PasswordSchema+digits)
    * [.letters()](#PasswordSchema+letters)
    * [.uppercase()](#PasswordSchema+uppercase)
    * [.lowercase()](#PasswordSchema+lowercase)
    * [.symbols()](#PasswordSchema+symbols)
    * [.spaces()](#PasswordSchema+spaces)

<a name="new_PasswordSchema_new"></a>

### new PasswordSchema()
Creates a password-validator schema

<a name="PasswordSchema+validate"></a>

### passwordSchema.validate(pwd) ⇒ <code>boolean</code>
Method to validate the password against schema

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
**Returns**: <code>boolean</code> - Boolean value indicting the validity
          of the password as per schema  

| Param | Type | Description |
| --- | --- | --- |
| pwd | <code>string</code> | password to valdiate |

<a name="PasswordSchema+not"></a>

### passwordSchema.not()
Rule to invert the next applied rules.
All the rules applied after 'not' will have opposite effect,
until 'has' rule is applied

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+has"></a>

### passwordSchema.has()
Rule to invert the effects of 'not'
Apart from that, 'has' is also used
for decoratvie purposes

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+isMin"></a>

### passwordSchema.isMin(num)
Rule to specify a minimum length of the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  

| Param | Type | Description |
| --- | --- | --- |
| num | <code>number</code> | minimum length |

<a name="PasswordSchema+isMax"></a>

### passwordSchema.isMax(num)
Rule to specify a maximum length of the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  

| Param | Type | Description |
| --- | --- | --- |
| num | <code>number</code> | maximum length |

<a name="PasswordSchema+digits"></a>

### passwordSchema.digits()
Rule to mendate the presense of digits in the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+letters"></a>

### passwordSchema.letters()
Rule to mendate the presense of letters in the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+uppercase"></a>

### passwordSchema.uppercase()
Rule to mendate the presense of uppercase letters in the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+lowercase"></a>

### passwordSchema.lowercase()
Rule to mendate the presense of lowercase letters in the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+symbols"></a>

### passwordSchema.symbols()
Rule to mendate the presense of symbols in the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
<a name="PasswordSchema+spaces"></a>

### passwordSchema.spaces()
Rule to mendate the presense of space in the password
It can be used along with 'not' to not allow spaces
in the password

**Kind**: instance method of <code>[PasswordSchema](#PasswordSchema)</code>  
