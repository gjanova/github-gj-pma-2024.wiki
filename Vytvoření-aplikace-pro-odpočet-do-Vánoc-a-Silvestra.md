Tato aplikace je určena k zobrazení odpočtu dnů, hodin, minut a sekund do Štědrého dne a Silvestra. Využíváme Kotlin a Android SDK. Kód je rozdělen do několika částí, přičemž každý krok přidává jednu funkcionalitu do aplikace. Začneme s nastavením základního rozhraní, přidáme buttony a postupně implementujeme logiku pro odpočítávání.

## **1. Nastavení View Bindingu**

Prvním krokem je aktivace View Bindingu, který usnadňuje práci s komponentami UI. V `build.gradle` (Module: app) přidáme následující kód pro povolení View Bindingu:

```gradle
android {
    ...
    viewBinding {
        enabled = true
    }
}
```

Poté v Kotlinovém souboru (MainActivity.kt) importujeme ViewBinding a inicializujeme ho:

```
package com.example.myapp015avanocniappka

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import com.example.myapp015avanocniappka.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Inicializace ViewBindingu
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Další logika aplikace sem
    }
}
```
## **2. Vytvoření Layoutu**
Nyní vytvoříme základní rozhraní aplikace, kde budou tlačítka pro Vánoce a Silvestra a TextView pro zobrazení odpočtu.

Vytvoříme layout soubor activity_main.xml v adresáři res/layout/:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:background="@drawable/christmas_background">

    <Button
        android:id="@+id/btnChristmas"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Vánoce"
        android:backgroundTint="@android:color/holo_blue_dark"
        android:textColor="@android:color/white" />

    <Button
        android:id="@+id/btnNewYear"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Silvestr"
        android:backgroundTint="@android:color/holo_blue_dark"
        android:textColor="@android:color/white" />

    <TextView
        android:id="@+id/tvCountdown"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Zbývající dny:"
        android:textSize="24sp"
        android:textColor="@android:color/black" />
</LinearLayout>
```
## **3. Přidání Listenerů pro Buttony**
Přidáme logiku pro tlačítka, která budou měnit časový odpočet na Vánoce nebo Silvestra. V MainActivity.kt přidáme naslouchací funkce pro tlačítka.
```
binding.btnChristmas.setOnClickListener {
    // Logika pro Vánoce
}

binding.btnNewYear.setOnClickListener {
    // Logika pro Silvestra
}
```

## **4. Výpočet a zobrazení odpočtu**
Nyní přidáme logiku pro výpočet a zobrazení času zbývajícího do události (Vánoce nebo Silvestra). K tomu použijeme CountDownTimer, který umožňuje odpočítávání v sekundách.
```
val christmas = Calendar.getInstance()
christmas.set(Calendar.MONTH, Calendar.DECEMBER)
christmas.set(Calendar.DAY_OF_MONTH, 24)
christmas.set(Calendar.HOUR_OF_DAY, 0)
christmas.set(Calendar.MINUTE, 0)
christmas.set(Calendar.SECOND, 0)

val christmasTimeInMillis = christmas.timeInMillis
startCountdown(christmasTimeInMillis)
```
Metoda startCountdown spuští odpočítávání a každou sekundu aktualizuje text v TextView:
```
private fun startCountdown(targetTimeInMillis: Long) {
    val currentTimeInMillis = System.currentTimeMillis()

    if (targetTimeInMillis < currentTimeInMillis) {
        binding.tvCountdown.text = "Událost již nastala!"
        return
    }

    countdownTimer = object : CountDownTimer(targetTimeInMillis - currentTimeInMillis, 1000) {
        override fun onTick(millisUntilFinished: Long) {
            val days = TimeUnit.MILLISECONDS.toDays(millisUntilFinished)
            val hours = TimeUnit.MILLISECONDS.toHours(millisUntilFinished) % 24
            val minutes = TimeUnit.MILLISECONDS.toMinutes(millisUntilFinished) % 60
            val seconds = TimeUnit.MILLISECONDS.toSeconds(millisUntilFinished) % 60

            binding.tvCountdown.text = String.format(
                "Zbývá: %d dní %02d:%02d:%02d",
                days, hours, minutes, seconds
            )
        }

        override fun onFinish() {
            binding.tvCountdown.text = "Štědrý den je tady!" // Nebo "Šťastný nový rok!"
        }
    }

    countdownTimer?.start()
}
```
## **5. Zastavení předchozího odpočtu (Flag)**
Pokud už běží odpočítávání pro jednu událost (např. Vánoce), a uživatel změní událost na Silvestra, musíme přerušit stávající odpočítávání.

```
countdownTimer?.cancel()
```

