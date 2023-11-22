User
- **id**: _int_
- **login**: _string_
- **password**: _string_
- **password_hash**: _string_
- **bmi**: _float_
- **bmr**: _float_

Recipes
- **id**: _int_
- **category**: _string_
- **type**: _string_
- **is_warm**: _bool_
- **flavour**: _string_

LocalRecipes
- **id**: _int_
- 

CookingHistory
- **id**: _int_
- **cook_id**: _int_
- **cooked_meal**: _int_
- **portions**: _int_
- **date**: _date_

Ingredients


Fridges


ShoppingLists


User_references
- **user_id**: _int_
- **excluded_ingredient_id**: _int_



ISSUES:
- ikony do skladniokow i dan: czy chcemy trzymac linki w bazie czy wsystkie ikony trzymac na froncie
- bmi, bmr: liczymy na froncie od nowa, czy trzymamy obecne bmi na backendzie
- https://vertabelo.com/blog/many-to-many-relationship/
