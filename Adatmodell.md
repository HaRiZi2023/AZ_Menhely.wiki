#Adatmodell

Az adatbázis hatékony kezelése és optimalizálása lehetővé teszi a rendszer gyors működését és a felhasználói élmény javítását. 
Az adatbázist a Backend Laravell 11 keretrendszer segítésével hoztuk létre. Az adatbázis felépítése az alábbi adatmodell szemlélteti:

![dbmodel](https://github.com/HaRiZi2023/AZ_Menhely/assets/127030468/5605a56b-d171-4bf9-b185-ae5bd524fb05)

## Users

Felhasználók adatait tárolja

- **id:** A felhasználó azonosítója
- **name:** A felhasználó teljes neve
- **email:** A felhasználó e-mail címe, bejelentkezéshez ezt használja
- **password:** A felhasználó jelszava, hashelve
- **address:** A felhasználó lakcíme
- **phone:** A felhasználó telefonszáma

## Founds

Bejelentett állatok adatait tárolja

- **id:** A bejelentett állat azonosítója
- **f_choice:** A bejelentett állat tipusa - Keres/Talált
- **f_species:** A bejelentett állat faja - Kutya, Macska
- **f_gender:** A bejelentett állat neme - Ismeretlen, Nőstény, Hím
- **f_injury:** A bejelentett állat látható sérülése - Ismeretlen, Igen, Nem
- **f_position:** A bejelentett állat lokációja
- **f_other:** A bejelentett állathoz egyéb megjegyzési lehetőség
- **f_image:** A bejelentett állatról vagy a környezetről készült kép

## Guests

- **id:** 
- **g_name:** 
- **g_chip:** 
- **g_species:** 
- **g_gender:** 
- **g_in_date:** 
- **g_in_place:**
- **g_out_date:** 
- **g_adoption:** 
- **g_other:** 
- **g_image:** 

## Adoptions

- **id:** 
- **a_date:** 
- **g_name:** 
- **u_name:** 
