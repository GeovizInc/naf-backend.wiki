# API Name

`API Path`

## Request

### Header
|Name|Value|Description|
|----|-----|-----------|
|`Authorization`|`Bearer %JWT%`|Authorization JSON Web Token|

### Query Parameters

| Name | Type | Description |
|------|------|-------------|
|`key`|`type`|field descritpion|

### Body

|Name|Type|Description|
|----|----|-----------|
|`name`|`type`|field description|

*Example:*
```json
{
    "key": "value"
}
```

## Response
`Status: 200 OK`

### Header
*None*

### Body

```json
{
    "key": "value"
}
```