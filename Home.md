package com.example.xianxing;

import android.content.Intent;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;

import androidx.annotation.Nullable;
import androidx.appcompat.app.AppCompatActivity;

public class tiaozhuan2Activity extends AppCompatActivity {
    private TextView xianshishuju;
    private Button xiayiye ,faxiaoxi,tiaozhuan;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.layout2_tiaozhuan1);
        initView();
        getData();
    }


    private void initView() {
        xianshishuju=findViewById(R.id.jieshoushuju);
        xiayiye=findViewById(R.id.xiayiye);
        tiaozhuan=findViewById(R.id.disan);
        faxiaoxi=findViewById(R.id.faxiaoxi);
        tiaozhuan.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent=new Intent(tiaozhuan2Activity.this, tiaozhuan3Activity.class);
                startActivity(intent);
            }
        });
        faxiaoxi.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent=new Intent(Intent.ACTION_VIEW);
                startActivity(intent);
            }
        });
        xiayiye.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                Intent intent=new Intent(Intent.ACTION_CALL_BUTTON);
                startActivity(intent);
            }
        });
    }
    private void getData() {
        Intent intent=getIntent();
        String da=intent.getStringExtra("d");
        xianshishuju.setText(da);
    }
}
