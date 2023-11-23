# Entities
https://lucid.app/lucidchart/invitations/accept/inv_2bc26a24-f2de-448e-a1ca-e838483a6386

User
- **id**: _int_, **PK**
- **login**: _string_
- **password**: _string_
- **bmi**: _float_
- **bmr**: _float_

UserInfo
- **user**: _User_, **FK**
- **is_male**: _bool_
- **height**: _float_
- **weight**: _float_
- **age**: _int_
- **excluded_ingredients**|| _many_to_many_ : _Ingredients_
- **favourite_recipes**|| _many_to_many_ : _Recipes_
- **stored_ingredients**: _Ingredient, through=Storerooms_

Ingredient    --      _zawiera także ingredients: vege, gluten itp, aby łatwo można było je wykluczyć z diety_
- **id**: _int_, **PK**
- **name**: _string_
- **unit_name**: _string_
- **icon_link**: _string_

Recipe
- **id**: _int_, **PK**
- **name**: _string_
- **ingredients**: _Ingredient, through=RecipeIngredients_
- **steps**: _string_
- **is_warm**: _bool_
- **type**: _string_
- **categories**|| _many_to_many_ : _Category_
- **flavours**|| _many_to_many_ : _Flavour_
- **icon_link**: _string_
- **is_public**: _bool_
- **author**: _User_, **FK**    //jeśli is_public == false: author_id = null

CookingHistory
- **id**: _int_, **PK**
- **user**: _User_, **FK**
- **recipe**: _Recipe_, **FK**
- **portions**: _int_
- **date**: _date_

Flavour
- **id**: _int_, **PK**
- **name**: _string_

Category
- **id**: _int_, **PK**
- **name**: _string_

*********************************************************************************************
# N:N Holders

RecipeIngredients
- **recipe**: _Recipe_, **FK**
- **ingredient**: Ingredient, **FK**
- **quantity**: _float_

Storerooms
- **user**: _User_, **FK**
- **ingredient**: Ingredient, **FK**
- **quantity**: _float_
- **is_shopping_list**: _bool_