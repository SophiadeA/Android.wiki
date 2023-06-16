Sophia e Victor C.
3 jogo

MainActive - Menu


import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
package com.example.myapplication;

import androidx.appcompat.app.AppCompatActivity;



import java.security.AccessController;

public class MainActivity extends AppCompatActivity {



Button btnsobre;
Button btnquintal;
Button btnjogos;
Button btnroupas;
   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

   btnsobre = findViewById(R.id.btnsobre);
   btnquintal= findViewById(R.Id.btnquintal);
   btnjogos= findViewById(R.Id.btnjogos);
   btnroupas= findViewById(R.Id.btnroupas);


   btnsobre.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intents = new Intent(MainActivity.this, MainActivity2.class);
           startActivity(intents);
       }

   });
 btnquintal.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentq = new Intent(MainActivity.this, MainActivity3.class);
           startActivity(intentq);
       }

   });
 btnroupas.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentr = new Intent(MainActivity.this, MainActivity4.class);
           startActivity(intentr);
       }

   });
 btnjogos.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentj = new Intent(MainActivity.this, MainActivity5.class);
           startActivity(intentj);
       }

   });

Intent intentms = getIntent();
Intent intentmr = getIntent();
Intent intentmq = getIntent();
Intent intentmj = getIntent();

ImageButton btnpou;
btnpou = findViewById(R.id.btnpou);
btnface.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
 Uri urip = Uri.parce(https://pou.fandom.com/f);         
Intent ipou = new Intent(Intent.ACTION_VIEW,urip);
startActivity(Intent.createChooser(ipou, getString(R.string.chNavegador)));

       }

   });
   }

}



MainActive2

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
package com.example.myapplication;

import androidx.appcompat.app.AppCompatActivity;



import java.security.AccessController;

public class MainActivity extends AppCompatActivity {


ImageButton btnface;
ImageButton btnInta;
ImageButton btnTwi;
Button btnmenus;

   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

   Intent intents = getIntent();
   btnmenus = findViewById(R.id.btnmenus);
   btnmenus.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentms = new Intent(MainActivity2.this, MainActivity.class);
           startActivity(intentms);

       }

   });
 btninsta = findViewById(R.id.btninsta);
btninsta.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
 Uri urii = Uri.parce(https://instagram.com/pou.gram?igshid=MzRlODBiNWFlZA==);         
Intent iinsta = new Intent(Intent.ACTION_VIEW,uri);
startActivity(Intent.createChooser(iinta, getString(R.string.chNavegador)));

       }

   });
btnface = findViewById(R.id.btnface);
btnface.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
 Uri urif = Uri.parce(https://m.facebook.com/mypou?wtsid=rdr_0yK1sScqfIDVPMe75);         
Intent iface = new Intent(Intent.ACTION_VIEW,uri);
startActivity(Intent.createChooser(iinta, getString(R.string.chNavegador)));

       }

   });

btntwi = findViewById(R.id.btntwi);
btntwi.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
 Uri urit = Uri.parce(https://twitter.com/PouAlien);         
Intent itw = new Intent(Intent.ACTION_VIEW,urit);
startActivity(Intent.createChooser(itw, getString(R.string.chNavegador)));

       }

   });


}

}

MainActive3

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
package com.example.myapplication;

import androidx.appcompat.app.AppCompatActivity;



import java.security.AccessController;

public class MainActivity extends AppCompatActivity {



Button btnmenuq;

   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

   Intent intentmq = getIntent();
   btnmenuq = findViewById(R.id.btnmenuq);
   btnmenuq.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentmq = new Intent(MainActivity3.this, MainActivity.class);
           startActivity(intentmq);
       }

   });

}

}

MainActive4

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
package com.example.myapplication;

import androidx.appcompat.app.AppCompatActivity;



import java.security.AccessController;

public class MainActivity extends AppCompatActivity {



Button btnmenur;

   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

   Intent intents = getIntent();
   btnmenur = findViewById(R.id.btnmenus);
   btnmenur.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentmr = new Intent(MainActivity4.this, MainActivity.class);
           startActivity(intentmr);
       }

   });

ImageButton btnloja;
btnloja = findViewById(R.id.btnloja);
btnface.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
 Uri uril = Uri.parce(https://www.zazzle.com/store/poustore);     
Intent iloja = new Intent(Intent.ACTION_VIEW,uril);
startActivity(Intent.createChooser(iloja, getString(R.string.chNavegador)));

       }

   });

}

}

MainActive5

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
package com.example.myapplication;

import androidx.appcompat.app.AppCompatActivity;



import java.security.AccessController;

public class MainActivity extends AppCompatActivity {



Button btnmenus;

   @Override
   protected void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       setContentView(R.layout.activity_main);

   Intent intents = getIntent();
   btnmenus = findViewById(R.id.btnmenus);
   btnmenus.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View view) {
           Intent intentms = new Intent(MainActivity2.this, MainActivity.class);
           startActivity(intentms);
       }

   });

}

}
