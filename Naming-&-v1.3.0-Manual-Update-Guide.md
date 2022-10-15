This project is previously named "Coon", by an online business name generator without any background acknowledge or concept of the literal meaning.

My thoughts are simple, "con-" for "conversion", a mistype of "coin", and a same pronunciation "cone🍦" with a food I'm in favor.

However, after the terrible, horrifing tragedy happened recently, the name is abandoned and changed since v1.3.0.

My sincerly apologize for any unconfort that might arouse. #BlackLivesMattters🕊✌🏿

## Migration Guide

For new users (which doesn't installed any version prior v1.2.0 before), you can just follow the normal [Installation & Setup](./Installation-&-Setup) Guide.

For old users (which has installed any version prior v1.2.0 before), auto update should bring all your existed data to the new version. However, if you encountered any problem, read the guide beblow.

If you do not bother losing your existed favorite currencies, a quick fixup...
* Remove two directory (type the magic argument `cur workflow:opendata` in Alfred can help navigate to these directory)
  * `~/Library/Application Support/Alfred/Workflow Data/tech.tomy.coinc`
  * `~/Library/Application Support/Alfred/Workflow Data/tech.tomy.coon`
* Open Alfred Preference, remove the workflow
* Reinstall by following the [Installation & Setup](./Installation-&-Setup) Guide.

If you have a long list of favorites currencies list and prefer not to reinstall and rebuild the workflow...
* Open `~/Library/Application Support/Alfred/Workflow Data` in Finder (type the magic argument `cur workflow:opendata` in Alfred can help navigate to this directory)
* Find `settings.json` from either `tech.tomy.coon` or `tech.tomy.coinc`, make a copy of this file
* Make sure there is only `tech.tomy.coinc` directory and remove `tech.tomy.coon` if it exist
* Place `settings.json` under  `tech.tomy.coinc` directory
* Open Alfred Preference > Workflows, right click on `Conic`, choose `Edit Details`
* Change Bundle Id to `tech.tomy.coinc` if it's not
* Quit and relaunch Alfred, everything should works now