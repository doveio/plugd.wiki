```python
class Plugd(object):
    __init__(file_path):
        Parameter:
            file_path: file path to the config file

    is_valid_plugin(plugin_instance):
        Checks if the plugin is inherited from PlugdBase class
        Parameter:
            plugin_instance: instance of the plugin

        Return: bool

    get_plugin(plugin_name):
        Returns plugin instances for plugin given
        Parameter:
            plugin_name: name of the plugin to import and instance
        

    get_plugins():
        Returns plugin instances for all plugins in the config
        Return: list

    get_plugin_module(plugin_name):
        Returns the module of plugin
        Parameter:
            plugin_name: name of the plugin to import

    run_plugin(plugin_name):
        Executes the specific plugin

    run_plugins():
        Runs all plugins listed in the config
        Return: bool

    list_plugins():
        List all plugins from the config
        Return: dict

    file_path:
        returns config file path
        Return: str

    config:
        returns the loaded config
        Return: Dict

    errors:
        Return: list