# Principy ukládání dat v Android vývoji

V Androidu existuje několik způsobů, jak ukládat data. Každý z nich je vhodný pro jiný typ dat a situaci, a proto je důležité rozumět jejich vlastnostem a výhodám.

## 1. SharedPreferences
- **Účel**: Ukládání malého množství jednoduchých dat, jako jsou nastavení (klíč-hodnota).
- **Fungování**: Data se ukládají v XML souborech, což je vhodné pro základní informace (např. uživatelské preference).
- **Výhody**: Data jsou persistentní, tedy přístupná aplikaci i po jejím zavření a znovuotevření. Vhodné pro jednoduché datové typy, jako jsou boolean, int, float, long, string.
- **Nevýhody**: Nevhodné pro větší objemy dat nebo složitější struktury.

### Ukázkový kód:
```java
SharedPreferences sharedPref = getSharedPreferences("MyPrefs", Context.MODE_PRIVATE);
SharedPreferences.Editor editor = sharedPref.edit();
editor.putString("key", "value");
editor.apply(); 
```

## 2. Internal Storage
- **Účel**: Ukládání dat do souborů v interním úložišti zařízení, které jsou přístupné pouze dané aplikaci.
- **Fungování**: Data uložená v interním úložišti jsou chráněná a nejsou přístupná jiným aplikacím. Vhodné pro citlivá data nebo data, která nemají být sdílena s ostatními aplikacemi nebo uživateli.
- **Výhody**: 
  - Data jsou bezpečnější, protože jsou přístupná jen aplikaci.
  - Není potřeba žádné zvláštní oprávnění od uživatele.
- **Nevýhody**: 
  - Omezená kapacita (závisí na velikosti interního úložiště zařízení).
  - Data nejsou přístupná uživateli mimo aplikaci (např. nelze je prohlížet v aplikaci pro správu souborů).

### Ukázkový kód pro zápis do souboru:
```java
String filename = "myfile";
String fileContents = "Hello World";
FileOutputStream fos = openFileOutput(filename, Context.MODE_PRIVATE);
fos.write(fileContents.getBytes());
fos.close();
```

## 3. External Storage
- **Účel**: Ukládání dat do externího úložiště zařízení, jako je SD karta nebo sdílené úložiště, které může být přístupné i jiným aplikacím a uživateli.
- **Fungování**: Data uložená v externím úložišti mohou být sdílena mezi aplikacemi nebo přístupná uživateli přes správce souborů. Externí úložiště je vhodné pro velké soubory, které by mohly překročit kapacitu interního úložiště.
- **Výhody**:
  - Větší úložná kapacita než v interním úložišti.
  - Data jsou přístupná i mimo aplikaci, např. v aplikaci pro správu souborů.
- **Nevýhody**:
  - Data mohou být smazána uživatelem nebo jinými aplikacemi.
  - Externí úložiště vyžaduje zvláštní oprávnění od uživatele (pro Android 6.0 a novější).
  - Méně bezpečné než interní úložiště, protože k datům mohou přistupovat i jiné aplikace.
  
### Oprávnění:
Pro zápis a čtení z externího úložiště je třeba přidat tato oprávnění do manifestu:
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

#### Ukázkový kód pro zápis do externího úložiště:
```
if (isExternalStorageWritable()) {
    File file = new File(getExternalFilesDir(null), "myfile.txt");
    try {
        FileOutputStream fos = new FileOutputStream(file);
        fos.write("Hello World".getBytes());
        fos.close();
    } catch (IOException e) {
        e.printStackTrace();
    }
}

```
#### Ukázkový kód pro čtení z externího úložiště:
```
if (isExternalStorageReadable()) {
    File file = new File(getExternalFilesDir(null), "myfile.txt");
    try {
        FileInputStream fis = new FileInputStream(file);
        BufferedReader reader = new BufferedReader(new InputStreamReader(fis));
        StringBuilder sb = new StringBuilder();
        String line;
        while ((line = reader.readLine()) != null) {
            sb.append(line);
        }
        fis.close();
    } catch (IOException e) {
        e.printStackTrace();
    }
}

```
#### Kontrola dostupnosti externího úložiště:
```
public boolean isExternalStorageWritable() {
    String state = Environment.getExternalStorageState();
    return Environment.MEDIA_MOUNTED.equals(state);
}

public boolean isExternalStorageReadable() {
    String state = Environment.getExternalStorageState();
    return Environment.MEDIA_MOUNTED.equals(state) || Environment.MEDIA_MOUNTED_READ_ONLY.equals(state);
}

```
## 4. SQLite
- **Účel**: Ukládání strukturovaných dat do relační databáze pomocí vestavěné databáze SQLite. Vhodné pro složitější datové struktury a větší objemy dat.
- **Fungování**: SQLite je lehká, vestavěná databáze podporující standardní SQL dotazy. Umožňuje vytvářet tabulky, vkládat, aktualizovat, mazat a načítat data pomocí SQL příkazů.
- **Výhody**:
  - Kompletní SQL databáze bez potřeby externího serveru.
  - Dobře optimalizované pro práci s velkými objemy strukturovaných dat.
  - Podporuje transakce, indexy a další klíčové funkce SQL databází.
- **Nevýhody**:
  - Vyžaduje znalost SQL dotazů.
  - Databázi je potřeba ručně spravovat, včetně migrací při změně struktury databáze.

### Ukázkový kód pro vytvoření databáze a tabulky:
```java
public class MyDatabaseHelper extends SQLiteOpenHelper {
    private static final String DATABASE_NAME = "mydatabase.db";
    private static final int DATABASE_VERSION = 1;

    public MyDatabaseHelper(Context context) {
        super(context, DATABASE_NAME, null, DATABASE_VERSION);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        String CREATE_TABLE = "CREATE TABLE Users (" +
                "id INTEGER PRIMARY KEY AUTOINCREMENT, " +
                "name TEXT, " +
                "email TEXT)";
        db.execSQL(CREATE_TABLE);
    }

    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS Users");
        onCreate(db);
    }
}
```
#### Ukázkový kód pro vložení dat do tabulky:
```
SQLiteDatabase db = getWritableDatabase();
ContentValues values = new ContentValues();
values.put("name", "John");
values.put("email", "john@example.com");
db.insert("Users", null, values);

```
#### Ukázkový kód pro načtení dat z tabulky:
```
SQLiteDatabase db = getReadableDatabase();
String[] projection = {
    "id",
    "name",
    "email"
};

Cursor cursor = db.query(
    "Users",    // Tabulka
    projection, // Sloupce, které chceme vrátit
    null,       // WHERE clause
    null,       // WHERE arguments
    null,       // GROUP BY clause
    null,       // HAVING clause
    null        // ORDER BY clause
);

while (cursor.moveToNext()) {
    long userId = cursor.getLong(cursor.getColumnIndexOrThrow("id"));
    String userName = cursor.getString(cursor.getColumnIndexOrThrow("name"));
    String userEmail = cursor.getString(cursor.getColumnIndexOrThrow("email"));
}
cursor.close();
```
#### Ukázkový kód pro aktualizaci dat:
```
SQLiteDatabase db = getWritableDatabase();
ContentValues values = new ContentValues();
values.put("name", "John Updated");

String selection = "id = ?";
String[] selectionArgs = { "1" };

int count = db.update(
    "Users",    // Tabulka
    values,     // Nové hodnoty
    selection,  // WHERE clause
    selectionArgs // WHERE arguments
);
```
## 5. Room Database
- **Účel**: Room je knihovna poskytující abstrakční vrstvu nad SQLite databází, která usnadňuje správu databází a poskytuje výhody jako compile-time kontrolu SQL dotazů, bezpečnější a efektivnější práci s daty a integraci s architektonickými komponentami jako LiveData a ViewModel.
- **Fungování**: Room umožňuje snadno definovat entity (datové modely) a Data Access Objects (DAO) pro interakci s databází. Room automaticky generuje kód pro správu databáze a poskytuje typově bezpečné rozhraní pro práci s databází.

### Komponenty Room:
1. **Entity**: Reprezentuje tabulku v databázi.
2. **DAO (Data Access Object)**: Rozhraní pro definování operací CRUD (Create, Read, Update, Delete).
3. **Database**: Abstraktní třída, která spojuje entity a DAO s databází.

### Výhody:
- Compile-time kontrola SQL dotazů.
- Snadnější správa migrací databáze.
- Podpora architektonických komponent jako LiveData a RxJava.
- Minimalizace boilerplate kódu.

### Nevýhody:
- Při použití složitějších SQL dotazů může být Room omezující a je potřeba napsat vlastní SQL dotazy.
- U menších projektů může Room působit jako "overhead" kvůli dodatečné vrstvě abstrakce.

### Nastavení Room:
1. Přidání závislostí do `build.gradle`:
```gradle
dependencies {
    implementation "androidx.room:room-runtime:2.2.5"
    annotationProcessor "androidx.room:room-compiler:2.2.5"
}
```
## 6. Content Providers
- **Účel**: Content Providers slouží k výměně dat mezi různými aplikacemi na Androidu. Umožňují jedné aplikaci zpřístupnit svá data jiným aplikacím v kontrolovaném a bezpečném prostředí.
- **Fungování**: Content Providers umožňují aplikacím ukládat a načítat data prostřednictvím URI (Uniform Resource Identifier) a zajišťují bezpečnostní kontrolu přístupu k těmto datům. Používají se hlavně pro sdílení dat mezi aplikacemi, ale mohou být také využívány pro vnitřní práci s daty v rámci jedné aplikace.

### Hlavní komponenty:
1. **Content URI**: Identifikátor pro přístup k datům, která jsou zpřístupněna Content Providerem.
2. **Content Resolver**: Poskytuje metody pro interakci s Content Providery. Aplikace, která chce přistupovat k datům jiných aplikací, používá Content Resolver.
3. **Content Provider**: Implementuje CRUD operace (Create, Read, Update, Delete) pro zpřístupnění dat.

### Výhody:
- Bezpečné a kontrolované sdílení dat mezi aplikacemi.
- Umožňuje aplikacím přistupovat k různým typům dat (např. kontakty, multimédia).
- Může sloužit jako rozhraní pro práci s interními daty aplikace.

### Nevýhody:
- Složitější nastavení a implementace.
- Vyšší režie při práci s daty než přímá práce s databází či souborovým systémem.

### Použití Content Providers:
Content Providers jsou již použity v mnoha systémech Androidu, např. k získání kontaktů nebo médií. Vlastní Content Provider můžete implementovat například pro sdílení dat mezi vašimi vlastními aplikacemi.

### Základní operace s Content Providers:
- **Insert**: Vloží nová data.
- **Query**: Načte data.
- **Update**: Aktualizuje existující data.
- **Delete**: Smaže data.

### Ukázka definice Content Provideru:

1. **Vytvoření třídy Content Provider**:
```java
public class MyContentProvider extends ContentProvider {

    private static final String AUTHORITY = "com.example.mycontentprovider";
    private static final String PATH_USERS = "users";
    public static final Uri CONTENT_URI = Uri.parse("content://" + AUTHORITY + "/" + PATH_USERS);
    private SQLiteDatabase database;

    @Override
    public boolean onCreate() {
        MyDatabaseHelper dbHelper = new MyDatabaseHelper(getContext());
        database = dbHelper.getWritableDatabase();
        return (database != null);
    }

    @Override
    public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        return database.query("users", projection, selection, selectionArgs, null, null, sortOrder);
    }

    @Override
    public Uri insert(Uri uri, ContentValues values) {
        long rowId = database.insert("users", null, values);
        if (rowId > 0) {
            Uri _uri = ContentUris.withAppendedId(CONTENT_URI, rowId);
            getContext().getContentResolver().notifyChange(_uri, null);
            return _uri;
        }
        throw new SQLException("Failed to add a record into " + uri);
    }

    @Override
    public int delete(Uri uri, String selection, String[] selectionArgs) {
        return database.delete("users", selection, selectionArgs);
    }

    @Override
    public int update(Uri uri, ContentValues values, String selection, String[] selectionArgs) {
        return database.update("users", values, selection, selectionArgs);
    }

    @Override
    public String getType(Uri uri) {
        return null; // Vrátí MIME typ dat
    }
}
```
## 7. DataStore
- **Účel**: DataStore je moderní úložiště klíč-hodnota na Androidu, které nahrazuje tradiční `SharedPreferences`. Nabízí efektivnější a bezpečnější způsob ukládání malých datových souborů a podporuje asynchronní operace.
- **Fungování**: DataStore ukládá data buď v jednoduchém klíč-hodnota páru pomocí **Preferences DataStore**, nebo ve formátu protobuf pomocí **Proto DataStore**. Data jsou ukládána a načítána asynchronně, což eliminuje riziko blokování hlavního vlákna.

### Typy DataStore:
1. **Preferences DataStore**: Používá se pro ukládání neserializovaných jednoduchých dat, podobně jako `SharedPreferences`.
2. **Proto DataStore**: Umožňuje ukládání serializovaných objektů s použitím protokolu protobuf (pro složitější struktury dat).

### Výhody:
- Asynchronní ukládání a načítání dat.
- Lepší bezpečnost a výkon než `SharedPreferences`.
- Podpora pro komplexnější datové struktury s použitím protobuf.
- Jednodušší migrace mezi různými verzemi struktury dat.

### Nevýhody:
- Pro jednodušší aplikace může být `Preferences DataStore` považováno za složitější než `SharedPreferences`.
- Pro použití **Proto DataStore** je nutné nastavit a pracovat s protobuf, což vyžaduje určitou přípravu a pochopení této technologie.

### Základní kroky pro práci s DataStore:

1. Přidání závislostí do `build.gradle`:
```gradle
dependencies {
    implementation "androidx.datastore:datastore-preferences:1.0.0"
    implementation "androidx.datastore:datastore-core:1.0.0"
}
```
## 8. Cloud-based storage
- **Účel**: Cloud-based storage umožňuje ukládání dat na vzdálených serverech (v cloudu), což usnadňuje přístup k těmto datům z různých zařízení a aplikací. Tato technologie je ideální pro sdílení a zálohování dat, a také pro aplikace, které potřebují synchronizovat data mezi zařízeními a uživatelskými účty.
- **Fungování**: Cloudové úložiště poskytuje API, které umožňuje aplikacím nahrávat, stahovat a manipulovat s daty. Tento přístup eliminuje potřebu lokálního úložiště a zároveň poskytuje šifrování, zálohování a škálovatelnost.

### Typy Cloudového úložiště:
1. **File-based storage**: Ukládání souborů (např. obrázků, videí, dokumentů) na serveru, který je přístupný přes API. 
2. **Database-based storage**: Ukládání dat do databází na cloudu, které umožňují pokročilé operace s daty jako dotazy, transakce a indexování.
3. **Object storage**: Ukládání objektů, které mohou obsahovat jakýkoli typ dat, ve formě, která je rychle přístupná a snadno škálovatelná.

### Výhody:
- **Škálovatelnost**: Data mohou růst podle potřeby bez nutnosti spravovat vlastní hardware.
- **Zálohování a obnova**: Cloudové služby často automaticky zálohují data, což zajišťuje ochranu proti ztrátě dat.
- **Přístup odkudkoli**: Data jsou dostupná přes internet, což umožňuje přístup z jakéhokoli zařízení.
- **Synchronizace**: Možnost synchronizace dat mezi více zařízeními a uživatelskými účty.
- **Bezpečnost**: Šifrování dat a autentizace pro zabezpečení přístupu k citlivým informacím.

### Nevýhody:
- **Závislost na internetovém připojení**: Přístup k datům je možný pouze s internetovým připojením.
- **Bezpečnostní rizika**: I když cloudové služby nabízejí šifrování, existují rizika spojená s ochranou dat, pokud jsou servery napadeny.
- **Omezený přístup k souborům**: Některé služby mohou mít omezenou kontrolu nad daty nebo mohou nastavit restrikce pro přístup a manipulaci s daty.

### Příklady populárních cloudových úložišť:
1. **Google Drive**: Poskytuje úložný prostor pro osobní i pracovní soubory. Umožňuje sdílení a spolupráci na dokumentech.
2. **Dropbox**: Populární pro synchronizaci a sdílení souborů mezi různými zařízeními a platformami.
3. **iCloud**: Nabízí úložiště pro zařízení Apple a podporuje synchronizaci mezi produkty jako iPhone, iPad, Mac.
4. **Amazon S3 (Simple Storage Service)**: Nabízí objektové úložiště pro vývojáře a firmy, které potřebují ukládat velká množství dat.
5. **Microsoft OneDrive**: Umožňuje ukládání a sdílení dokumentů a souborů v rámci ekosystému Microsoftu.

### Použití cloudového úložiště na Androidu:
Pro práci s cloudovým úložištěm můžete použít různé SDK, například:
- **Google Drive API**: Umožňuje aplikacím přístup k souborům uloženým na Google Drive.
- **Firebase Cloud Storage**: Poskytuje možnost ukládání a načítání souborů z cloudového úložiště Google Firebase.

### Práce s Google Drive API:
1. **Přidání závislosti do `build.gradle`**:
```gradle
dependencies {
    implementation 'com.google.android.gms:play-services-drive:17.0.0'
}
```