User
- **id**: _int_, **PK**
- **login**: _string_
- **password**: _string_
- **bmi**: _float_
- **bmr**: _float_

UserInfo
- **user_id**: _int_, **PK**, **FK**
- **is_male**: _bool_
- **height**: _float_
- **weight**: _float_
- **age**: _int_
- **excluded_ingredients**|| _many_to_many_ : _Ingredients_
- **favourite_recipes**|| _many_to_many_ : _Recipes_

Ingredient    --      _zawiera także ingredients: vege, gluten itp, aby łatwo można było je wykluczyć z diety_
- **id**: _int_, **PK**
- **name**: _string_
- **unit_name**: _string_
- **icon_link**: _string_

Storerooms                  _(N:N holder)_
- **user_id**: _int_, **FK**
- **ingredient_id**: _int_, **FK**
- **quantity**: _float_
- **is_shopping_list**: _bool_

Recipe
- **id**: _int_, **PK**
- **name**: _string_
- **recipe_ingredients**|| _many_to_many_ : _Ingredients_
- **steps**: _string_
- **is_warm**: _bool_
- **type**: _string_
- **category**: _string_
- **flavour**: _string_
- **categories**|| _many_to_many_ : _Category_
- **flavours**|| _many_to_many_ : _Flavour_
- **icon_link**: _string_
- **is_public**: _bool_
- **author_id**: _int_, **FK**    //jeśli is_public == false: author_id = null

CookingHistory
- **id**: _int_, **PK**
- **user_id**: _int_, **FK**
- **recipe_id**: _int_, **FK**
- **portions**: _int_
- **date**: _date_

Flavour
- **id**: _int_, **PK**
- **name**: _string_

Category
- **id**: _int_, **PK**
- **name**: _string_

*********************************************************************************************

FavouriteRecipes     _(N:N holder)_
- **user_id**: _int_
- **recipe_id**: _int_

RecipeIngredients        _(N:N holder)_
- **recipe_id**: _int_
- **ingredient_id**: _int_
- **quantity**: _float_

UserPreferences          _(N:N holder)_
- **user_id**: _int_
- **excluded_ingredient_id**: _int_