## estate:
* **location** {}
* **address** {}
* **user** {}
* **images** [{image}]
* price
* description
* **comments** [{}]
* **reactions** [{}]
* status
* size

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
* rating
* status: active, disabled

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

## search_query
* query
