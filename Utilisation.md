## Description

Voici la liste des packages disponibles:
* [file](#file) : utilitaires de gestion de fichiers
* [string](#string) : utilitaires de gestion de chaîne de caractères
* [date](#date) : utilitaires de gestion de dates
* [system](#system) : utilitaires de gestion des interactions avec le system

<a name="file"></a>

## Fichier

<u>Exemple</u>: lecture/écriture/copie de fichier

<a name="string"></a>

## Chaîne de caractères

```
public class StringUtil {
   public static String removeAllCharOccurrence(String str, char aChar) {...}

   public static String sqlToJavaName(String columnName) {...}

   public static String javaToSqlName(String propertyName) {...}
}
```

#### removeAllCharOccurrence

Permet de supprimer les occurences de ```aChar``` dans la chaîne de caractères ```str```.


#### sqlToJavaName

Convertit un nom de colonne au format SQL en un nom de propriété au format Java

```java
StringUtil.javaToSqlName("securityId")
```
retourne ```"SECURITY_ID"```


#### javaToSqlName

Convertit un nom de propriété au format Java en un nom de colonne au format SQL

```java
StringUtil.sqlToJavaName("COMPANY_LABEL")
```
retourne "companyLabel"

<a name="date"></a>

## Date

#### Représentation des périodes (yyyyMM)


#### Méthodes utilitaires de manipulation de dates

La classe ```DateUtil``` offre les méthodes utilitaires suivantes :

```
public static String getUSCurrentDate();
public static Date getCurrentDate();
public static String getUSDate(Date date);
public static String getUSDate(long millis);
public static String getUSDate(String date);
public static String getTimestampDate(Date date);
public static String getFrenchDate(Date date);

public static Date parseUSDate(String date);
public static Date parseFrenchDate(String date);
public static Date parseTimestampDate(String date);

public static String shiftUSDate(String dateToShift, int nbOfDays);
public static Date shiftDate(Date dateToShift, int nbOfDays);
public static boolean hasDateChanged(Date oldDate, String newDate);
public static int getYear(Date date);
```


<table style='background-color: #FFFFCE;'>
       <colgroup><col width='24'><col></colgroup>
         <tr>
           <td valign='top'><img src='attachments/warning.gif' width='16' height='16' align='absmiddle' alt='' border='0'></td>
           <td><p>
A noter que :<br/>
* le format US se présente sous la forme 'yyyy-MM-dd'<br/>
* le format français se présente sous la forme 'dd/MM/yyyy'<br/>
* le format du timestamp se présente sous la forme 'yyyy-MM-dd HH:mm:ss'<br/>
</p></td>
          </tr>
</table>


<a name="system"></a>

## System

<u>Exemple</u>: ```WindowsExec``` exécution de commandes DOS dans windows<br/>
<u>Exemple</u>: ```ClassUtil``` Récupération de la version d'un jar<br/>