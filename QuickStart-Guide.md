First, download Relaxation. You can download the current state of the "master" branch [here](https://github.com/cfchris/Relaxation/archive/master.zip). Or you can download specific versions [here](https://github.com/cfchris/Relaxation/tags). Unzip the archive.

Inside of the archive is a folder called "Relaxation" containing a "Relaxation.cfc". Put that folder wherever you want (in "/com" is always nice).

Place the following code somewhere in your application initialization code. I would recommend onApplicationStart. However, you may put it wherever you like as long as it's initialized before you need it.

    /* The constructor arg can be a relative or absolute path to a JSON config file or a structure. */
    /* setBeanFactory() accepts any component that has a "getBean(BeanName)" method. */
    application.Relaxation = new com.Relaxation.Relaxation( "./RestConfig.json" ).setBeanFactory( application.BeanFactory );

Place the following code somewhere. I would recommend in the onRequest method in the Application.cfc in the base bath or your REST api (e.g. {wwwroot}/rest).