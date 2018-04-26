The vFeed Professional vulnerability & threat services supports the integration of third-party plugins. This feature is only taking effect whenever a valid subscription for the plugin is available.

The plugins can be checkout from our GitHub [repository](https://github.com/vfeedio/plugins)  

The plugins are loaded from the API `pyvfeed`:

    import importlib
    sys.path.append("..")
    
    module = str.join('.', ('plugins', plg_name, 'api'))
    api_class = getattr(importlib.import_module(module),"api")
    api_class().test()

The plugins are loaded from the API `pyvfeed`:
