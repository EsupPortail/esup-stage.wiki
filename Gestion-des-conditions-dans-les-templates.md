Dans les modèles (templates) de convention de stage, il est possible d'afficher les variables en fonction de conditions. Les conditions, pour fonctionner, doivent respecter les règles suivantes : <br>

**1. Conditions simples :**<br>
$IF condition<br>
Contenu si la condition est vraie.<br>
$ELSE<br>
Contenu si la condition est fausse.<br>
$ENDIF<br>

**2. Conditions multiples**<br>
$IF condition1<br>
Contenu si condition1 est vraie.<br>
$ELSEIF condition2<br>
Contenu si condition2 est vraie.<br>
$ELSE<br>
Contenu si aucune condition n'est vraie.<br>
$ENDIF<br>

**3. Utilisation avec des variables dynamiques**<br>
$IF user.name != ''<br>
Bonjour, ${user.name} !<br>
$ELSE<br>
Bonjour, utilisateur anonyme.<br>
$ENDIF<br>

**4. La structure $IF ... $FI**<br>
Cela encadre une condition. Si la condition est vraie (c'est-à-dire que _convention.montantGratification_ n'est pas vide), le contenu placé entre $IF et $ENDIF sera affiché.<br>

**5. Opérateurs logiques**<br>
![image](https://github.com/user-attachments/assets/fe18f0b8-1f06-4c17-813e-bc8868b60c62)

**Attention :** veuillez utiliser uniquement les simples quotes (pas celles courbées) lorsque vous utilisez cette syntaxe.
