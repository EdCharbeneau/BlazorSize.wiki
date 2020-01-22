Welcome to the BlazorSize wiki!

Organize later

## Reference the JavaScript interop
```html
    @*<script src="_content/BlazorPro.BlazorSize/blazorSize.js"></script>*@
    <script src="_content/BlazorPro.BlazorSize/blazorSize.min.js"></script>
```

## Inject the service
```csharp
services.AddScoped<ResizeListener>();
//services.AddResizeListener(options =>
//                            {
//                                options.ReportRate = 300;
//                                options.EnableLogging = true;
//                                options.SuppressInitEvent = true;
//                            });
```

## Import the namespace

```html
@using BlazorPro.BlazorSize
```

## Pub / Sub

```html
@implements IDisposable
@inject ResizeListener listener
@page "/"

<h3>Height: @browser.Height</h3>
<h3>Width: @browser.Width</h3>
<h3>MQ: @IsSmallMedia</h3>
```
```csharp
@code {

    BrowserWindowSize browser = new BrowserWindowSize();

    bool IsSmallMedia = false;


    protected override void OnAfterRender(bool firstRender)
    {
        if (firstRender)
        {
            listener.OnResized += WindowResizedA;
        }
    }

    void IDisposable.Dispose()
    {
        listener.OnResized -= WindowResizedA;
    }

    async void WindowResizedA(object _, BrowserWindowSize window)
    {
        browser = window;
        IsSmallMedia = await listener.MatchMedia(Breakpoints.XLargeUp);
        StateHasChanged();
    }
}
```