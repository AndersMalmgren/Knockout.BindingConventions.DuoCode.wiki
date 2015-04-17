Lets say you have this ViewModel

```javascript
namespace ViewModels
{
    public class SampleViewModel
    {
    }
}
```

You can bind it to a view using the convention below were _sampleView_ is a instance of SampleViewModel on a parent context
```html
<div data-name="sampleView"></div>
```

This will be resolved by the template convention and custom DuoCode view locator to a view name named _ViewModels.SampleView_