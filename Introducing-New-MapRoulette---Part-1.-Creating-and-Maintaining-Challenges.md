In the following series of articles -- this is the first installment -- we will introduce you to different parts of New MapRoulette: the new metrics, searching and discovering Challenges, how to create a great Challenge, solving Tasks in your area, Surveys.. But we wanted to start with the part we have been paying the most attention to: creating and maintaining Challenges.

## Users, Projects and Challenges

Like before, MapRoulette's Tasks are organized in Challenges. New MapRoulette also has Projects as an organization layer on top of Challanges. Each Project can have as many challenges as you want. To access the brand new Projects and Challenges administration screens in MapRoulette, you will need to be signed in. This happens, as before, through OpenStreetMap using the OAuth mechanism. MapRoulette receives your OSM username and user ID and creates a MapRoulette account with that information. (If you want to see what MapRoulette receives about you, inspect `https://www.openstreetmap.org/api/0.6/user/details`.)

When you sign in to MapRoulette for the first time, an empty Project is created for you. See this as your own personal MapRoulette playground. To manage your Project and create new Challenges, you will work with the Administration screen. Let's look at that next.

## Managing your Project

You can access your Project's Administration screen by clicking on 'Projects' in the left sidebar.

![projects](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-06-30%2009.56.14.png)

*Project Administration screen*

You will see that you have exactly one project. This should be all you need in most cases, because a Project can have as many challenges as you like. In any case, you cannot create new projects yourself. You can ask to have other users added to your Project so you can work together on Challenges, but right now you will have to ask me to add them. We can also create more projects for you, but again, you will need to just ask at `maproulette@maproulette.org`.

You can inspect and change a small number of things about your brand new Project here. To change, access the Project edit screen by clicking 'Options' to the right and then 'Edit'.

![project-options](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-06-30%2010.02.02.png)

* **Visibility** - If you set your project to Visible, all Challenges under it that are also set to Visible will appear in on the MapRoulette home page map view, in Search results, and in the metrics. Effectively, making your Project visible **publishes** any Challenges under it that are also Visible. You can still share static Challenge URLs for any of your Challenges with people and it will work. So until you set your Project to Visible, you can see your Project as testing ground for Challenges.

* **Name** - Your Project name is set for you and will be something like `Project_12345`, where `12345` will be your OSM user ID. Right now, you cannot change this.

* **ID** - Your Project ID is important to note if you intend to use the MapRoulette API to create or maintain Challenges.

* **Description** - A descriptive line about your Project. This is not used right now.

Most importantly, the Project view is your gateway to creating new Challenges! So let us dive into that.

## Creating a Challenge

Under your Project's Options menu, you will find the option to create a new Challenge. Selecting this will open the Challenge creation wizard, which consists of three screens.

### 1. Basic Challenge information

In the first screen, you will enter the basic information about your challenge. We will walk you through the mechanics of these options without paying too much attention to what you should enter to create a great Challenge that is user friendly and fun. There will be a separate installment of this series dedicated to just that!

![screen1](https://s3-us-west-2.amazonaws.com/blog-image-hosting/maproulette-challenge-wizard-screen-1.png)

* **Visible** - Decide if your Challenge should be visible. Unless you are really confident in creating new Challenges, we would recommend leaving this at `false` at first. Especially if you already set your parent Project to visible (see above). Setting your Challenge's visibility to `true` will make it appear on the home page, in the Challenge search, and in the metrics - but only if the parent Project is **also** visible.

* **Name** - Your Challenge name as it will appear in many places throughout the interface. This is also what your challenge will be searchable by using the Search box. This field is required, and only supports plain text.

* **Description** - A longer description where you can explain in more detail what the challenge is about. This field is optional, and supports Markdown.

* **Blurb** - A brief description of your challenge, which will be shown when you click on the marker that represents your Challenge on the MapRoulette home page map. This field supports Markdown.

* **Instruction** - The instruction tells a mapper how to resolve a Task in your Challenge. This is what mappers see in the top left corner every time a task is loaded, and is the primary piece of information for the mapper about how to solve the task, so think about this field carefully. You can include links to the OSM wiki or any other hyperlink if you want, because this field supports Markdown. This field is required. 

* **Difficulty** - Choose between Easy, Normal and Difficult to give an indication to mappers what skill level is required to resolve the Tasks in your Challenge.

Once you filled out at least the required fields, continue to page 2 where we will take care of your Challenge's Task geometries.

### 2. Creating Tasks

Every Task in MapRoulette basically consists of a geometry. A point, line or polygon indicating on the map where it is that you want the mapper to pay attention to. This screen lets you define the Tasks for your Challenge by telling MapRoulette about the geometries.

![screen2](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-06-30%2015.24.07.png)

There are three ways to feed geometries into your challenge: via an Overpass query, via a GeoJSON file on your computer, or via a URL pointing to a GeoJSON file on the internet.

#### Via Overpass

The Overpass API is a powerful querying interface for OpenStreetMap data. It does not work on the live OSM database, but the data you get from Overpass is usually just a few minutes old. Using [Overpass QL](), the Overpass Query Language, you can define exactly which OSM objects you want to load into your Challenge as Tasks. There are a few caveats:

* If you want to query for ways, please include `out body geom qt` as your first `out` statement, so that the node locations are fetched together with the ways. See this example:

```
[timeout:180];
(
	way[highway=secondary](area:3600161993); - 
	way[highway=secondary](area:3600161993)(newer:"2013-01-01T00:00:00Z");
);
out body geom qt;
```

(This gets all `highway=secondary` in Utah that have not been edited since 1-1-2013.)

* You do not need to set an `[out:json]` output format statement, MapRoulette will add that to ensure Overpass returns JSON.
* If you do not start with a `[timeout:X]` statement, MapRoulette will try the request with a short timeout of 25 seconds. If Overpass cannot fulfil the request within that time, it will fail and no tasks will be loaded.
* Use [Overpass Turbo](http://overpass-turbo.eu) to tweak and test your queries. With some small modifications, you can usually paste your queries from there. If it does not seem to work, please try:
  * Removing comments
  * Removing [out:xml] or other output format directive;
  * Ensuring your `out` statement is `out body geom qt`.

#### Via GeoJSON

The other option is to use a GeoJSON file you already have. This could be great if you have an approved source of external data you would like to manually add to OSM. Tools like [QGIS](https://gis.stackexchange.com/questions/91812/convert-shapefiles-to-geojson) and [gdal](http://www.gdal.org/drv_geojson.html) can convert things like Shapefiles to GeoJSON. When you convert, make sure that you use unprojected lon/lat on the WGS84 datum (EPSG:4326), because this is what MapRoulette uses internally.

The only difference between using a local file and a URL is where you tell MapRoulette to get it from. If you use a URL, make sure you point to the raw GeoJSON file, not a page that contains a link to the file, or MapRoulette will not be able to make sense of it.

![geojson](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-07-01%2011.18.33.png)

*An example of a (long) GeoJSON URL ready to be consumed by MapRoulette*

### 3. Priorities

The third, optional step is defining priorities for your challenge. This allows you to make sure certain tasks are shown before others. For example, if you have a Challenge that involves `secondary` and `tertiary` ways, you could set the default priority to Medium and add a filter that says `highway=secondary` ways should be treated as High priority:

![prios](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-07-01%2011.31.42.png)

You can skip this step altogether if you do not need certain tasks to be prioritized.

### Finishing up

You are now ready to post your Challenge. Do this by clicking 'Complete' at the top of the wizard screen. Next, MapRoulette will spring into action. It will create your Challenge and fetch the Task data. You will be returned to the Project Administration screen, where you will now see your brand new Challenge:

![admin](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-07-01%2011.36.20.png)

The Status column will say 'Loading Tasks' at first as it is fetching the data from your file or the internet. It will not automatically update, so if you are anxious, you can refresh the page until you see the Task count climb up as Tasks are created. If all went well, it will finally say 'Complete'.

## Maintenance

Now that your Challenge exists in MapRoulette, there are quite a few things you can do with it. The first thing you may want to try is to click 'View' in the Options menu next to your Challenge in the Administration screen to get an overview map of your Tasks. You can click on any of them to reveal a button that takes you straight to that task.

![overview](https://s3-us-west-2.amazonaws.com/blog-image-hosting/Screenshot%202016-07-01%2012.20.17.png)

*Overview map of a Challenge with a small number of Tasks in Utah*

In the same Options menu, there are a few maintenance functions.

* **Edit** - This takes you back to the Challenge wizard where you can change most things using the same interface you used to create the Challenge. One thing you cannot change is the Task source. Use this function to make your challenge visible or invisible as well.
* **Clone** - This lets you make an exact copy of the Challenge. This can be useful if you want to deploy several very similar challenges, for example in different regions. If you do this, make sure you change your cloned Challenge's name, because names need to bu unique.
* **Delete** - This deletes your Challenge. Be careful, there is no confirmation prompt! Select this option and your Challenge is gone forever.
* **New Task** - This lets you manually add a new Task to the Challenge.
* **View Metrics** -- View the metrics specifically for your Challenge.
* **View** - See an overview map of the Challenge, as we saw just now.
* **Rebuild** - This lets you retrieve the Tasks from the source again. If you know the source GeoJSON or Overpass result has changed, this function will update the Challenge to reflect the current status of the source.
* **Start** - This takes you to a random Task so you can start fixing your own Challenge as a normal user.

If you want to share your new Challenge with other mappers, use the permalink:

`http://maproulette.org/map/<id>`

Where `<id>` is your Challenge's ID as shown in the Administration screen. This URL works regardless whether the Challenge is visible or not. So if you want have a 'private' challenge for a mapping party or OSM event to work on with a limited group, just set your Challenge or Project to invisible and share the URL.

## Closing Thought

Our hope is that we have given you all the tools you need to create a Challenge. We believe that we made it as easy as possible from a MapRoulette perspective. But still, you need to have access to a GeoJSON file or know how to write an Overpass QL query. Not everybody can. We would still like for anyone who has an idea for a Challenge to be able to propose it and get help publishing it on MapRoulette. If you do have an idea but you are not sure how to turn it into the necessary input for MapRoulette, please submit the idea at the [Challenge Ideas repository](https://github.com/maproulette/challenge-ideas/issues). Someone will be able to help you turn it into a Challenge!