# Krok 1: Vytvoření nového projektu

# Krok 2: Úprava AndroidManifest.xml
Otevři soubor AndroidManifest.xml ve složce app/src/main.
Nahraď obsah souboru následujícím kódem:

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    package="com.example.semestraln_aplikace">

    <!-- Povolení pro odesílání notifikací -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" tools:targetApi="33"/>

    <!-- Povolení pro Google Play Services -->
    <uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="com.google.android.gms.permission.AD_ID_COLLECTION" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Semestralní_aplikace"
        tools:targetApi="31">

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@style/Theme.Semestralní_aplikace">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity
            android:name=".LoginActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@style/Theme.Semestralní_aplikace"/>

        <activity
            android:name=".RegisterActivity"
            android:exported="true"
            android:label="@string/app_name"
            android:theme="@style/Theme.Semestralní_aplikace"/>

        <receiver android:name=".ReminderReceiver" />

        <!-- Přidání konfigurace Google Play Services -->
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />

    </application>
</manifest>
```

# Krok 3: Vytvoření základní aktivity (MainActivity)
Vytvoř nový Kotlin soubor a pojmenuj ho MainActivity.kt.

Přidej následující kód do souboru MainActivity.kt:

```
package com.example.semestraln_aplikace

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import androidx.activity.viewModels
import androidx.appcompat.app.AppCompatActivity
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.RecyclerView
import com.example.hlidaniapitnehorezimu.viewmodel.WaterIntakeViewModel

class MainActivity : AppCompatActivity() {
    private val waterIntakeViewModel: WaterIntakeViewModel by viewModels()
    private lateinit var adapter: WaterIntakeAdapter

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val amountEditText: EditText = findViewById(R.id.amountEditText)
        val addButton: Button = findViewById(R.id.addButton)
        val recyclerView: RecyclerView = findViewById(R.id.recyclerView)

        adapter = WaterIntakeAdapter(waterIntakeViewModel.allIntakes)
        recyclerView.layoutManager = LinearLayoutManager(this)
        recyclerView.adapter = adapter

        addButton.setOnClickListener {
            val amountText = amountEditText.text.toString()
            val amount = amountText.toIntOrNull()

            if (amount != null && amount > 0) {
                waterIntakeViewModel.addWaterIntake(amount)
                adapter.notifyDataSetChanged() // Aktualizace adaptérů po přidání nového záznamu
                amountEditText.text.clear()
            } else {
                amountEditText.error = "Prosím, zadejte platné množství"
            }
        }
    }
}
```

# Krok 4: Vytvoření XML souboru rozložení (activity_main.xml)
Otevři složku res/layout a vytvoř nový XML soubor s názvem activity_main.xml.

Přidej následující kód do souboru activity_main.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp"
    tools:context=".MainActivity">

    <EditText
        android:id="@+id/amountEditText"
        android:layout_width="match_parent"
        android:layout_height="48dp"
        android:hint="Amount (ml)"/>

    <Button
        android:id="@+id/addButton"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Add Water Intake" />

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/recyclerView"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:orientation="vertical"/>
</LinearLayout>
```

# Krok 5: Přidání datové vrstvy
Vytvoř nový balíček s názvem data.

V balíčku data vytvoř nový Kotlin soubor s názvem WaterIntake.kt.

Přidej následující kód do souboru WaterIntake.kt:

```
package com.example.semestraln_aplikace.data

// Datová třída pro záznam o příjmu vody
data class WaterIntake(
    var id: String = "", // Identifikátor záznamu
    val amount: Int = 0, // Množství vody v mililitrech
    val timestamp: Long = 0L // Časové razítko záznamu (v milisekundách)
)
```

Krok 6: Vytvoření ViewModelu
Vytvoř nový balíček s názvem viewmodel.

V balíčku viewmodel vytvoř nový Kotlin soubor s názvem WaterIntakeViewModel.kt.

Přidej následující kód do souboru WaterIntakeViewModel.kt:

```
package com.example.semestraln_aplikace.viewmodel

import android.util.Log
import androidx.compose.runtime.mutableStateListOf
import androidx.lifecycle.ViewModel
import com.example.hlidaniapitnehorezimu.data.WaterIntake
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.firestore.FirebaseFirestore
import java.text.SimpleDateFormat
import java.util.*

class WaterIntakeViewModel : ViewModel() {
    private val db = FirebaseFirestore.getInstance() // Inicializace instance Firestore
    private val auth = FirebaseAuth.getInstance() // Inicializace instance FirebaseAuth

    val allIntakes = mutableStateListOf<WaterIntake>() // Mutable seznam pro uchování všech záznamů o příjmu vody

    init {
        fetchWaterIntakesFromFirestore() // Načtení záznamů o příjmu vody při inicializaci ViewModelu
    }

    // Funkce pro přidání záznamu o příjmu vody
    fun addWaterIntake(amount: Int) {
        val currentUser = auth.currentUser
        if (currentUser != null) { // Kontrola, zda je uživatel přihlášen
            val newIntake = WaterIntake(amount = amount, timestamp = System.currentTimeMillis()) // Vytvoření nového záznamu
            val documentReference = db.collection("users").document(currentUser.uid).collection("water_intakes").document() // Vytvoření odkazu na nový dokument v Firestore
            newIntake.id = documentReference.id // Nastavení ID nového záznamu
            documentReference.set(newIntake) // Uložení nového záznamu do Firestore
                .addOnSuccessListener {
                    allIntakes.add(newIntake) // Přidání záznamu do místního seznamu
                    allIntakes.sortByDescending { it.timestamp } // Seřazení záznamů podle časového razítka
                    Log.d("WaterIntakeViewModel", "DocumentSnapshot added with ID: ${newIntake.id}")
                }
                .addOnFailureListener { e ->
                    Log.w("WaterIntakeViewModel", "Error adding document", e)
                }
        } else {
            Log.w("WaterIntakeViewModel", "No current user")
        }
    }

    // Funkce pro načtení záznamů o příjmu vody z Firestore
    private fun fetchWaterIntakesFromFirestore() {
        val currentUser = auth.currentUser
        if (currentUser != null) { // Kontrola, zda je uživatel přihlášen
            db.collection("users").document(currentUser.uid).collection("water_intakes")
                .get()
                .addOnSuccessListener { result ->
                    allIntakes.clear() // Vyprázdnění místního seznamu
                    for (document in result) {
                        val intake = WaterIntake(
                            id = document.id,
                            amount = document.getLong("amount")?.toInt() ?: 0,
                            timestamp = document.getLong("timestamp") ?: 0L
                        )
                        allIntakes.add(intake) // Přidání načteného záznamu do místního seznamu
                    }
                    allIntakes.sortByDescending { it.timestamp } // Seřazení záznamů podle časového razítka
                    Log.d("WaterIntakeViewModel", "Fetched ${result.size()} water intake records")
                }
                .addOnFailureListener { exception ->
                    Log.w("WaterIntakeViewModel", "Error getting documents", exception)
                }
        } else {
            Log.w("WaterIntakeViewModel", "No current user")
        }
    }

    // Funkce pro získání denního příjmu vody
    fun getDailyIntake(): Map<String, Int> {
        val dailyIntake = mutableMapOf<String, Int>() // Mapa pro uchování denního příjmu vody
        val dateFormat = SimpleDateFormat("yyyy-MM-dd", Locale.getDefault()) // Formátovač datumu

        for (intake in allIntakes) {
            val date = dateFormat.format(Date(intake.timestamp)) // Formátování časového razítka na řetězec datumu
            dailyIntake[date] = (dailyIntake[date] ?: 0) + intake.amount // Přidání množství vody k odpovídajícímu dni v mapě
        }

        return dailyIntake // Návrat mapy denního příjmu vody
    }
}
```

# Krok 7: Přidání Firebase a Compose závislostí
Otevři build.gradle (Module: app) a přepiš celý kód tímto novým kódem:

```
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    kotlin("kapt") version "2.0.21"
    alias(libs.plugins.compose.compiler)
    id("com.google.gms.google-services")
}

android {
    namespace = "com.example.semestraln_aplikace"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.semestraln_aplikace"
        minSdk = 24
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        vectorDrawables {
            useSupportLibrary = true
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
    kotlinOptions {
        jvmTarget = "1.8"
    }
    buildFeatures {
        compose = true
    }
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.1"
    }
    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
        }
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.lifecycle.runtime.ktx)
    implementation(libs.androidx.activity.compose)
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.ui.tooling.preview)
    implementation(libs.androidx.material3)
    implementation(libs.androidx.appcompat)
    testImplementation(libs.junit)
    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
    androidTestImplementation(platform(libs.androidx.compose.bom))
    androidTestImplementation(libs.androidx.ui.test.junit4)
    debugImplementation(libs.androidx.ui.tooling)
    debugImplementation(libs.androidx.ui.test.manifest)

    // Room dependencies
    val room_version = "2.6.1"
    implementation("androidx.room:room-runtime:$room_version")
    implementation("androidx.room:room-ktx:$room_version")
    kapt("androidx.room:room-compiler:$room_version")

    implementation("androidx.recyclerview:recyclerview:1.3.2")

    // Kotlin Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.5.2")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.5.2")

    // Import the Firebase BoM
    implementation(platform("com.google.firebase:firebase-bom:33.7.0"))

    // Add Firebase products you want to use
    implementation("com.google.firebase:firebase-auth-ktx")
    implementation("com.google.firebase:firebase-firestore-ktx")
}
```

# Krok 8: Vytvoření přihlašovací aktivity (LoginActivity)
Vytvoř nový Kotlin soubor s názvem LoginActivity.kt:

Přidej následující kód do souboru LoginActivity.kt:

```
package com.example.semestraln_aplikace

import android.content.Intent
import android.os.Bundle
import android.util.Log
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.unit.dp
import com.example.hlidaniapitnehorezimu.ui.theme.Semestralní_aplikaceTheme
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.auth.FirebaseAuthInvalidCredentialsException
import com.google.firebase.auth.FirebaseAuthInvalidUserException

class LoginActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Semestralní_aplikaceTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    LoginScreen()
                }
            }
        }
    }
}

@Composable
fun LoginScreen() {
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    val auth = FirebaseAuth.getInstance()
    val context = LocalContext.current

    Column(
        modifier = Modifier
            .padding(16.dp)
            .fillMaxSize(),
        verticalArrangement = Arrangement.Center
    ) {
        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth()
        )

        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("Heslo") },
            modifier = Modifier.fillMaxWidth(),
            visualTransformation = PasswordVisualTransformation()
        )

        Button(
            onClick = {
                Log.d("LoginScreen", "Tlačítko Přihlásit se bylo kliknuto")
                Toast.makeText(context, "Přihlašování...", Toast.LENGTH_SHORT).show()
                auth.signInWithEmailAndPassword(email.trim(), password)
                    .addOnCompleteListener { task ->
                        if (task.isSuccessful) {
                            Log.d("LoginScreen", "Přihlášení úspěšné")
                            Toast.makeText(context, "Přihlášení úspěšné", Toast.LENGTH_SHORT).show()
                            val intent = Intent(context, MainActivity::class.java)
                            context.startActivity(intent)
                            (context as? ComponentActivity)?.finish()
                        } else {
                            task.exception?.let {
                                Log.e("LoginScreen", "Přihlášení selhalo: ${it.message}")
                                when (it) {
                                    is FirebaseAuthInvalidUserException -> {
                                        Toast.makeText(context, "Email není registrován", Toast.LENGTH_SHORT).show()
                                    }
                                    is FirebaseAuthInvalidCredentialsException -> {
                                        if (it.message?.contains("The email address is badly formatted") == true) {
                                            Toast.makeText(context, "Emailová adresa je špatně formátována", Toast.LENGTH_SHORT).show()
                                        } else {
                                            Toast.makeText(context, "Přihlášení selhalo: ${it.message}", Toast.LENGTH_SHORT).show()
                                        }
                                    }
                                    else -> {
                                        Toast.makeText(context, "Přihlášení selhalo: ${it.message}", Toast.LENGTH_SHORT).show()
                                    }
                                }
                            }
                        }
                    }
            },
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = 8.dp)
        ) {
            Text("Přihlásit se")
        }

        TextButton(
            onClick = {
                val intent = Intent(context, RegisterActivity::class.java)
                context.startActivity(intent)
            },
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = 8.dp)
        ) {
            Text("Nemáte účet? Zaregistrujte se zde")
        }
    }
}
```

# Krok 9: Přidání registrační aktivity (RegisterActivity)
Vytvoř nový Kotlin soubor s názvem RegisterActivity.kt.

Přidej následující kód do souboru RegisterActivity.kt:

```
package com.example.semestraln_aplikace

import android.content.Intent
import android.os.Bundle
import android.util.Log
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.input.PasswordVisualTransformation
import androidx.compose.ui.unit.dp
import com.example.hlidaniapitnehorezimu.ui.theme.Semestralní_aplikaceTheme
import com.google.firebase.auth.FirebaseAuth

class RegisterActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Semestralní_aplikaceTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    RegisterScreen()
                }
            }
        }
    }
}

@Composable
fun RegisterScreen() {
    var email by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    val auth = FirebaseAuth.getInstance()
    val context = LocalContext.current

    Column(
        modifier = Modifier
            .padding(16.dp)
            .fillMaxSize(),
        verticalArrangement = Arrangement.Center
    ) {
        OutlinedTextField(
            value = email,
            onValueChange = { email = it },
            label = { Text("Email") },
            modifier = Modifier.fillMaxWidth()
        )

        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("Heslo") },
            modifier = Modifier.fillMaxWidth(),
            visualTransformation = PasswordVisualTransformation()
        )

        Button(
            onClick = {
                Log.d("RegisterScreen", "Tlačítko Registrovat bylo kliknuto")
                auth.createUserWithEmailAndPassword(email, password)
                    .addOnCompleteListener { task ->
                        if (task.isSuccessful) {
                            Log.d("RegisterScreen", "Registrace úspěšná")
                            Toast.makeText(context, "Registrace úspěšná", Toast.LENGTH_SHORT).show()
                            val intent = Intent(context, MainActivity::class.java)
                            context.startActivity(intent)
                            (context as? ComponentActivity)?.finish()
                        } else {
                            task.exception?.let {
                                Log.e("RegisterScreen", "Registrace selhala: ${it.message}")
                                Toast.makeText(context, "Registrace selhala: ${it.message}", Toast.LENGTH_SHORT).show()
                            }
                        }
                    }
            },
            modifier = Modifier
                .fillMaxWidth()
                .padding(top = 8.dp)
        ) {
            Text("Registrovat se")
        }
    }
}
```

# Krok 10: Vytvoření třídy pro připomenutí (ReminderReceiver)
Vytvoř nový Kotlin soubor s názvem ReminderReceiver.kt.

Přidej následující kód do souboru ReminderReceiver.kt:

```
package com.example.semestraln_aplikace

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat

class ReminderReceiver : BroadcastReceiver() {

    override fun onReceive(context: Context, intent: Intent) {
        val builder = NotificationCompat.Builder(context, "WATER_REMINDER_CHANNEL")
            .setSmallIcon(R.drawable.ic_notification)
            .setContentTitle("Připomenutí")
            .setContentText("Nezapomeňte se napít vody!")
            .setPriority(NotificationCompat.PRIORITY_DEFAULT)

        with(NotificationManagerCompat.from(context)) {
            notify(1, builder.build())
        }
    }
}
```


# Krok 11: Přidání konfigurace připomenutí a notifikací
Přidej do manifestu následující řádky:

```
<receiver android:name=".ReminderReceiver" />
```


Přidej do MainActivity metodu createNotificationChannel a funkci setReminder:

```
package com.example.semestraln_aplikace

import android.app.AlarmManager
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.os.Build
import android.os.Bundle
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.activity.viewModels
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.unit.dp
import com.example.hlidaniapitnehorezimu.ui.theme.Semestralní_aplikaceTheme
import com.example.hlidaniapitnehorezimu.viewmodel.WaterIntakeViewModel
import com.google.firebase.FirebaseApp
import com.google.firebase.auth.FirebaseAuth

class MainActivity : ComponentActivity() {

    private val waterIntakeViewModel: WaterIntakeViewModel by viewModels()

    private val requestPermissionLauncher = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { isGranted: Boolean ->
        if (!isGranted) {
            Toast.makeText(this, "Notifikace jsou vypnuty.", Toast.LENGTH_SHORT).show()
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        FirebaseApp.initializeApp(this)

        val auth = FirebaseAuth.getInstance()
        if (auth.currentUser == null) {
            val intent = Intent(this, LoginActivity::class.java)
            startActivity(intent)
            finish()
            return
        }

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            requestPermissionLauncher.launch(android.Manifest.permission.POST_NOTIFICATIONS)
        }

        setContent {
            Semestralní_aplikaceTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    MainContent(waterIntakeViewModel)
                }
            }
        }

        createNotificationChannel()
    }

    private fun createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
            val name = "Water Reminder Channel"
            val descriptionText = "Channel for water reminder notifications"
            val importance = NotificationManager.IMPORTANCE_DEFAULT
            val channel = NotificationChannel("WATER_REMINDER_CHANNEL", name, importance).apply {
                description = descriptionText
            }
            val notificationManager: NotificationManager = getSystemService(NOTIFICATION_SERVICE) as NotificationManager
            notificationManager.createNotificationChannel(channel)
        }
    }
}

fun setReminder(context: Context, interval: Long) {
    val alarmManager = context.getSystemService(Context.ALARM_SERVICE) as AlarmManager
    val intent = Intent(context, ReminderReceiver::class.java)
    val pendingIntent = PendingIntent.getBroadcast(
        context, 0, intent, PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
    val triggerTime = System.currentTimeMillis() + interval * 60 * 1000

    alarmManager.setRepeating(AlarmManager.RTC_WAKEUP, triggerTime, interval * 60 * 1000, pendingIntent)
}
```

# Krok 12: Vytvoření adaptérů a souboru rozložení
Vytvoř nový XML soubor s názvem water_intake_item.xml ve složce res/layout.

Přidej následující kód do souboru water_intake_item.xml:

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:padding="8dp">

    <TextView
        android:id="@+id/amountTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="18sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/timestampTextView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="14sp" />
</LinearLayout>
```

Vytvoř nový Kotlin soubor s názvem WaterIntakeAdapter.kt.

Přidej následující kód do souboru WaterIntakeAdapter.kt:

```
package com.example.semestraln_aplikace

import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.TextView
import androidx.recyclerview.widget.RecyclerView
import com.example.hlidaniapitnehorezimu.data.WaterIntake
import java.text.SimpleDateFormat
import java.util.Locale

class WaterIntakeAdapter(private val waterIntakes: List<WaterIntake>) :
    RecyclerView.Adapter<WaterIntakeAdapter.WaterIntakeViewHolder>() {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): WaterIntakeViewHolder {
        val itemView = LayoutInflater.from(parent.context).inflate(R.layout.water_intake_item, parent, false)
        return WaterIntakeViewHolder(itemView)
    }

    override fun onBindViewHolder(holder: WaterIntakeViewHolder, position: Int) {
        val current = waterIntakes[position]
        holder.amountTextView.text = "${current.amount} ml"
        holder.timestampTextView.text = formatTimestamp(current.timestamp)
    }

    override fun getItemCount() = waterIntakes.size

    private fun formatTimestamp(timestamp: Long): String {
        val sdf = SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault())
        return sdf.format(timestamp)
    }

    class WaterIntakeViewHolder(itemView: View) : RecyclerView.ViewHolder(itemView) {
        val amountTextView: TextView = itemView.findViewById(R.id.amountTextView)
        val timestampTextView: TextView = itemView.findViewById(R.id.timestampTextView)
    }
}
```





