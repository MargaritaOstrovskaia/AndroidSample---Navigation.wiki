## SampleViewPager app

<img src="https://github.com/MargaritaOstrovskaia/AndroidSample---Navigation/blob/master/screenshots/img_svp_1.png" height="25%" width="25%"> <img src="https://github.com/MargaritaOstrovskaia/AndroidSample---Navigation/blob/master/screenshots/img_svp_2.png" height="25%" width="25%"> <img src="https://github.com/MargaritaOstrovskaia/AndroidSample---Navigation/blob/master/screenshots/img_svp_3.png" height="25%" width="25%">

### 1. add dependency for tabs in gradle
`implementation 'com.google.android.material:material:1.2.0-alpha06'`

### 2. create fragments

CatFragment.java
```java
public class CatFragment extends Fragment {

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_cat, container, false);
    }
}
```

fragment_cat.xml
```xml
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".CatFragment">

    <ImageView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:src="@drawable/img_cat" />

</FrameLayout>
```

### 3. Create FragmentPagerAdapter
SimpleFragmentPagerAdapter.java
```java
class SimpleFragmentPagerAdapter extends FragmentPagerAdapter {
    private Context mContext;

    SimpleFragmentPagerAdapter(@NonNull FragmentManager fm, Context context) {
        super(fm);
        mContext = context;
    }

    @NonNull
    @Override
    public Fragment getItem(int position) {
        switch (position) {
            case 0:
                return new CatFragment();
            case 1:
                return new DogFragment();
            default:
                return new OtherPetFragment();
        }
    }

    @Override
    public int getCount() {
        return 3;
    }

    @Nullable
    @Override
    public CharSequence getPageTitle(int position) {
        switch (position) {
            case 0:
                return mContext.getString(R.string.fragment_1);
            case 1:
                return mContext.getString(R.string.fragment_2);
            default:
                return mContext.getString(R.string.fragment_3);
        }
    }
}
```

4. Update MainActivity
MainActivity.java
```java
public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Find the view pager that will allow the user to swipe between fragments
        ViewPager viewPager = findViewById(R.id.view_pager);

        // Create an adapter that knows which fragment should be shown on each page
        SimpleFragmentPagerAdapter adapter = new SimpleFragmentPagerAdapter(getSupportFragmentManager(), this);

        // Set the adapter onto the view pager
        viewPager.setAdapter(adapter);

        // Find the tab layout that shows the tabs
        TabLayout tabLayout = findViewById(R.id.sliding_tabs);

        // Connect the tab layout with the view pager.
        tabLayout.setupWithViewPager(viewPager);
    }
}
```

activity_main.xml
```xml
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".MainActivity">

    <com.google.android.material.tabs.TabLayout
        android:id="@+id/sliding_tabs"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:tabIndicatorColor="@color/colorAccent"
        app:tabSelectedTextColor="@android:color/white"
        app:tabBackground="@color/colorPrimary"
        app:tabTextColor="#A8A19E" />

    <androidx.viewpager.widget.ViewPager
        android:id="@+id/view_pager"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</LinearLayout>
```


