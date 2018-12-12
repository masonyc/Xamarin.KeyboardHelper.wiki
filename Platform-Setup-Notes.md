## Android

#### Setup

You must init the effect in MainActivity class under your android project to make it works.

```csharp
        protected override void OnCreate(Bundle savedInstanceState)
        {
            TabLayoutResource = Resource.Layout.Tabbar;
            ToolbarResource = Resource.Layout.Toolbar;

            base.OnCreate(savedInstanceState);
            global::Xamarin.Forms.Forms.Init(this, savedInstanceState);
            Xamarin.EnableKeyboardEffect.Droid.Effects.Init(this);//need this line to init effect in android
            LoadApplication(new App());
        }
```

## iOS

#### Setup

You must init the effect in AppDelegate class under your iOS project to make it works.

```csharp
        public override bool FinishedLaunching(UIApplication app, NSDictionary options)
        {
            global::Xamarin.Forms.Forms.Init();

            Xamarin.EnableKeyboardEffect.iOS.Effects.Init();//need this line to init effect in iOS

            LoadApplication(new App());
            return base.FinishedLaunching(app, options);
        }
```
