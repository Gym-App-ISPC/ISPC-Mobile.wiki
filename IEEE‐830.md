
## Modelo No Relacional

Dado el tamaño del diagrama, se provee un link a Figma con el mismo y un link a un drive con todos los diagramas donde se puede encontrar también.
La DB de gymApp Firebase se basa en un conjunto de colecciones en las que se encuentran:
EXERCISES, MEALS, PLANES, PLANES COMPRADOS, ROLES, ROUTINES, USERS

Campos utilizados en cada colección:
### EXERCISES:
caloriesBurned
description
duration
id
reps
sets
thumbnailUrl
title
type
videoUrl

### MEALS:
id
name

### PLANES:
descripcion
imagen
nombre
precio

### PLANES COMPRADOS:
nombre
planId
precio
userId


### ROLES:
name

### ROUTINES
exercises(array)
id
level
muscleGroup
thumbnailUrl
title
user

### USERS:
genre
height
imc
mail
password
role(mapa)
weight
weightGoal
name-deprecado-
lastname-deprecado-
createdAt-deprecado-
age-deprecado-

Nuestra DB de Firebase se basó en la DB de la página web:
referencia: [Link Figma - Modelo Relacional](https://www.figma.com/file/bqUxrwxBiMYcY1pWefEPMa/Untitled?type=whiteboard&node-id=0-1&t=cLRHTTy0dtKnUsz1-0)

<b style="font-weight:normal;" id="docs-internal-guid-faa173fe-7fff-3d30-1422-9e941f1feff1"><h3 dir="ltr" style="line-height:1.2;margin-left: 102pt;margin-top:6pt;margin-bottom:3pt;"><span style="font-size:13.999999999999998pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Sprint 2</span></h3><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Nomenclatura | User Story | Proyecto | Status
-- | -- | -- | --
#US01 | Como usuario quiero ver los planes disponibles y poder agregar al carrito | APP | IN PROGRESS
#US02 | Como usuario quiero poder editar o eliminar productos de mi carrito | APP | IN PROGRESS
#US03 | Como usuario quiero tener un espacio donde poder contactarme con la empresa | APP | IN PROGRESS
#US04 | Como usuario quiero tener la posibilidad de elegir entre un tema claro/oscuro | APP | READY
#US05 | Completar testing de la web pendiente del Sprint anterior | APP | CLOSED
#US06 | Como usuario quiero poder hacer clic en un botón y que me redirija al sitio web de GymApp | APP | IN PROGRESS
#US07 | Realizar el testing mobile | APP | IN PROGRESS
#US08 | Como usuario quiero poder modificar y eliminar mi cuenta | APP | IN REVIEW

</div><br /></b>
Link al drive:
https://drive.google.com/drive/u/0/folders/15w-5sQoqZgnGMksR9EcKpN843RBAixo4

[Documento IEEE830](https://docs.google.com/document/d/1cb5GHgDyKVyJCbQML_e9_iqjl6Ur8BwK/edit?usp=sharing&ouid=117202555107988384067&rtpof=true&sd=true)