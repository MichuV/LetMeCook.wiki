Users
- **id**: _int_
- **login**: _string_
- **password**: _string_
- **password_hash**: _string_
- **bmi**: _float_
- **bmr**: _float_

UserInfos
- **user_id**: _int_
- **is_male**: _bool_
- **height**: _float_
- **weight**: _float_
- **age**: _int_

UserPreferences          _(N:N holder)_
- **user_id**: _int_
- **excluded_ingredient_id**: _int_



Ingredients          _zawiera także igredients: vege, gluten itp, aby łatwo można było je wykluczyć z diety_
- **id**: _int_
- **name**: _string_
- **unit**: _string_



Recipes
- **id**: _int_
- **category**: _string_
- **type**: _string_
- **is_warm**: _bool_
- **flavour**: _string_
- **is_public**: _bool_
- **author_id**: _int_       //jeśli is_public == false: author_id = null



RecipeIngredients        _(N:N holder)_
- **recipe_id**: _int_
- **ingredient_id**: _int_
- **quantity**: _float_

CookingHistory
- **id**: _int_
- **user_id**: _int_
- **recipe_id**: _int_
- **portions**: _int_
- **date**: _date_



Storerooms                  _(N:N holder)_
- **user_id**: _int_
- **ingredient_id**: _int_
- **quantity**: _float_
- **is_shopping_list**: _bool_





ISSUES:
- ikony do skladniokow i dan: czy chcemy trzymac linki w bazie czy wsystkie ikony trzymac na froncie
- bmi, bmr: liczymy na froncie od nowa, czy trzymamy obecne bmi na backendzie
