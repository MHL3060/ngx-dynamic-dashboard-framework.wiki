Welcome to the ngx-dynamic-dashboard-framework wiki!

I am trying to refactor the ngx-dashboard-framework to a library and based on angular 10+

Things need to be done.

1.  upgrade to angular 10 (done)
1.  migrate the app to library based.
    1.   remove router library etc.....
1. remove gadgets. (it need to be in a different library). so we can make the dashboard more useful. IMO, gadgets can only for show case of the dashboard.
1. rename the entry point the directive.
1. make entry point directive take a GadgetFactory and board configurable Model.
1. clean up more.
1. set configurable configuration api endpoint to retrieve dashboard configuration.
1. remove jQuery and foomantic ui.
1. simplify the css.
1. enhancements:
   1. provide an option to save dashboard locally using localstorage or remotely. 
   1. permissions
