### ENTREGA SEMANA 8 ‐ GRUPO 18

Enlace a incidencias reportadas: https://github.com/jposoriob1/Pruebas_Automatizadas_Semana8/issues

Link a Documento estrategia de pruebas: https://docs.google.com/document/d/1yBvp-eOjJmoH6RE38P85eO9QH0cPzFcZK5FL4LbP_jA/edit?usp=sharing

Link al Video de presentacion: https://youtu.be/hoIBKX9SdbU

### Funcinalidades a probar
* 	Title & description - settings
* 	Publication Language - settings
* 	Meta data settings - settings
* 	X card - settings
* 	Facebook card - settings
* 	Social accounts - settings
* 	Make site private - settings
* 	Navigation - settings
* 	Announcement bar - Settings
* 	Membership - Settings
* 	Tiers - Settings
* 	Growth - Settings
* 	newsletters - Settings 



# Tabla de enumeracion de pruebas 

N | ESCENARIO | DATOS | HERRAMIENTA | OBJETIVOS | FUNCIONALIDAD
-- | -- | -- | -- | -- | --
1 | 01_site_title_datos_validos | aleatorio | cypress | Introducir valores validos en site title | Settings - site title
2 | 02_site_title_datos_invalidos | aleatorio | cypress | Introducir valores invalidos en site title ( expresion larga) | Settings - site title
3 | 03_site_description_datos_validos | aleatorio | cypress | Introducir valores validos en site tittle | Settings - site title
4 | 04_site_description_datos_invalidos | aleatorio | cypress | Introducir valores invalidos en site description ( expresion larga) | Settings - site title
5 | 05_Publication_lenguage_Invalido | aleatorio | cypress | Introducir valor invalido y guardar | Settings - Publication lenguage
6 | 06_Metadata_title_valido | aleatorio | cypress | Introducir valores validos en metadata title | Settings - metadata title
7 | 07_Metadata_title_invalido | aleatorio | cypress | Introducir valores invalidos en metadata title ( expresion larga) | Settings - metadata title
8 | 08_Metadata_description_valido | aleatorio | cypress | Introducir valores validos en metadata description | Settings - metadata description
9 | 09_Metadata_Description_invalido | aleatorio | cypress | Introducir valores invalidos en metadata description ( expresion larga) | Settings - metadata description
10 | 10_Newsletters_llenar_name_description_invalido | aleatorio | cypress | Introducir valores invalidos en newsleter name description ( expresion larga) | Settings - newsletters
11 | 11_X_title_datos_validos | aleatorio | cypress | Introducir valores validos en el titulo de X | Settings- X
12 | 12_X_title_datos_invalidos | aleatorio | cypress | Introducir valores invalidos en el titulo de X | Settings- X
13 | 13_X_description_datos_invalidos | aleatorio | cypress | Introducir valores invalidos en la descripcion de X | Settings- X
14 | 14_X_description_datos_validos | aleatorio | cypress | Introducir valores validos en la descripcion de X | Settings- X
15 | 15_Facebook_title_datos_invalidos | aleatorio | cypress | Introducir valores invalidos en el titulo de Facebook | Settings- Facebook
16 | 16_Facebook_title_datos_validos | aleatorio | cypress | Introducir valores validos en el titulo de Facebook | Settings- Facebook
17 | 17_Facebook_description_datos_validos | aleatorio | cypress | Introducir valores validos en la descripcion de Facebook | Settings- Facebook
18 | 18_Facebook_description_datos_invalidos | aleatorio | cypress | Introducir valores invalidos en la descripcion de Facebook | Settings- Facebook
19 | 19_social_accounts_url_facebook_datos_invalidos | aleatorio | cypress | Inroducir url invalida para red solcial Facebook | Settings-Social accounts
20 | 20_social_accounts_url_facebook_datos_validos | aleatorio | cypress | Inroducir url valida para red solcial Facebook | Settings-Social accounts
21 | 21_Url_valida_Xsoxial_account | apriori | cypress | se introduce url valida para red social X | Settings-Social accounts
22 | 22_Url_no_valida_Xsoxial_account | aleatorio | cypress | se introduce una url invalida con faker | Settings-Social accounts
23 | 23_make_site_private_settings_valid_password. | apriori | cypress | introducir cadena de 8 caracteres a priori, y hacer el sitio privado | Settings-Make site private
24 | 24_make_site_private_settings_invalid_password. | apriori | cypress | introducir cadena larga de 255 caracteres(invalida) a priori, y hacer el sitio privado | Settings-Make site private
25 | 25_ingresar_en_preview_sitio_previamente_asignado_privado(issue) | apriori | cypress | se introduce cadena de 8 caracteres previamente asignada a password del sitio, no se puede ingresar al sitio, el password se borra | Settings-Make site private-preview
26 | 26_add_item_primary_navigation_valid | aleatorio | cypress | se agrega nuevo item de navegación primaria con faker | Settings-Navigation
27 | 27_add_item_primary_navigation_invalid | apriori | cypress | se grega nuevo item de navegación primario con datos invalidos | Settings-Navigation
28 | 28_add_item_secondary_navigation_valid | aleatorio | cypress | se agrega nuevo item de navegación secundario con faker | Settings-Navigation
29 | 29_add_item_secondary_navigation_invalid | apriori | cypress | se grega nuevo item de navegación secundario con datos invalidos a priori | Settings-Navigation
30 | 30_ingresar_anuncio_desde_settings | apriori | cypress | se agrega anucio de mas de 700 caracteres | Settings-Announcement bar
31-34 | 31_32_33_34_portal_settings_1 | aleatorio | cypress | 31.) Probar settings del primer tab con una linea de 115  caracteres. 32.)  Probar settings del primer tab con una linea de mas de 115 caracteres. 33.)  Probar settings del primer tab con una palabra de mas de 115 caracteres. 34.) Probar settings del primer tab con una palabra de 110 caracteres. | Settings - Portal Settings first tab
35-39 | 35_36_37_38_39_portal_settings_2 | aleatorio | cypress | 35.) Probar settings del segundo tab con una linea de menos de 115 caracteres. 36.) Probar settings del segundo tab con una linea de MAS de 115 caracteres. 37.) Probar settings del segundo tab con una palabra de mas de 115 caracteres. 38.) Probar settings del segundo tab con una palabra de 110 caracteres. 39.) Probar settings del segundo tab con un espacio vacío. | Settings - Portal Settings second tab
40-45 | 40_41_42_43_44_45_portal_settings_3 | aleatorio | cypress | 40.) Probar settings del tercer tab con una linea de menos de 115 caracteres  41.) Probar settings del tercer tab con una linea de mas de 115 caracteres  42.) Probar settings del tercer tab con una palabra de mas de 115 caracteres 43.) Probar settings del tercer tab con una palabra de 110 caracteres  44.)  Probar settings del tercer tab con un espacio vacio 45.) Probar settings del tercer tab con un correo valido. | Settings - Portal Settings third tab
46-54 | 46_47_48_49_50_51_52_53_54_edit_tier | aleatorio | cypress | 46.) Se prueba un nombre en el edit tier con una linea de menos de 115 caracteres 47.)  Se prueba un nombre en el edit tier con una linea de mas de 115 caracteres  48.) Se prueba un nombre en el edit tier con una palabra de mas de 115 caracteres  49.) Se prueba un nombre en el edit tier con una palabra de 110 caracetres 50.) Se prueba una desciption en el edit tier con una linea de menos de 115 caracteres  51.) Editar  campo de descripcion en el edit tier con una linea de mas de 115 caracteres. 52.)  Editar  campo de descripcion en el edit tier con una palabra de mas de 115 caracteres. 53.)  Editar  campo de descripcion en el edit tier con una palabra de 110 caracteres. 54.)  Editar  campo de descripcion en el edit tier con un espacio vacio. | Settings - Edit tier card
55-57 | 55_56_57_growth_add_recommendation | aleatorio | cypress | 55.) Probar URL con una URL valida  56.) Probar UR con una linea de menos de 115 caracteres  57.) Probar URL con un espacio vacio | Settings - Growth add recommendation



