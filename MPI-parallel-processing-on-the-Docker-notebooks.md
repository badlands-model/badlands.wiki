Anywhere you see:

    from pyBadlands.model import Model as badlandsModel

replace it with

    from pyBadlands.remote import RemoteModel as badlandsModel

and the models should run in parallel automatically.

