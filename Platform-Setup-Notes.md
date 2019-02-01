## Android

#### Setup

You must init the effect in MainActivity class under your android project to make it works.

```csharp
        protected override void OnCreate(Bundle savedInstanceState)
        {
            base.OnCreate(savedInstanceState);
            global::Xamarin.Forms.Forms.Init(this, savedInstanceState);
            
            //need this line to init effect in android
            Xamarin.EnableKeyboardEffect.Platform.Droid.Effects.Init(this);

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

            //need this line to init effect in iOS
            Xamarin.EnableKeyboardEffect.Platform.iOS.Effects.Init();

            LoadApplication(new App());
            return base.FinishedLaunching(app, options);
        }
```
