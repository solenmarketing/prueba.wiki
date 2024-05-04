## Products

```mermaid

erDiagram

Product o|--|| Brand : contains
Product o|--|| Category : contains
Product o|--|| Images : contains

Product {
name string
description string
categoryId string
id string
objectID string
slug string
disabled boolean
createdAt number
modifiedAt number
images Images[]
retailPrice number
retailOfferPrice number
wholesalePrice number
wholesaleOfferPrice number
sku string
stock number
color string
products Product[]
sales number
brandId string
featured boolean
}

Brand {
name string
id string
objectID string
createdAt number
modifiedAt number
}

Category {
name string
id string
objectID string
hide boolean
categoryId string
createdAt number
modifiedAt number
}

Images {
originalName string
name string
fullResolution string
thumb_480 string
thumb_640 string
thumb_1200 string
type string
}
    
```

## Users

```mermaid

erDiagram

User o|--|| Images : contains

User {
name string
lastName string
email string
id string
objectID string
createdAt number
modifiedAt number
role Role
phone string
disabled boolean
sales number
avatar Image
}

```