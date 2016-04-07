## home:
* **location** {}
* **address** {}
* **user** {}
* **images** [{image}]
* price
* description
* **comments** [{}]
* **reactions** [{}]

## location:
* latitude
* longitude

## address:
* house_number
* street
* ward
* district
* city

## user:
* name
* email
* phone

## comments:
* content
* **user**{}
* post_date

## reaction: (like / dislike / report)
* **user**{}
* created_at
* action_type

## image:
* id_image
* url
