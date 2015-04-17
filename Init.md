Currently DuoCode does not support code to be executed on the fly when the javascript is included on the page. So the first thing that you need todo is to call _Binding.Init()_ from your DuoCode project

This will hook into the Vanilla _Knockout.BindingConventions_ library and override the different parts