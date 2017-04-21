One of the things that we needed to do in creating the Community Edition of OpenAM 11.0.3 was to ensure that it used the Community Edition OpenDJ 2.6.4 as it's embedded directory. 

If you modify the OpenDJ CE codebase and want to run with your own OpenDJ CE binary as the embedded OpenAM CE store then you will need to go through a similar process. 

NOTE - If you just want to build the OpenAM CE version these steps are not necessary. The existing build of OpenAM CE has the released version of OpenDJ CE as its embedded store already.

The process by which that was done was as follows:

1. Build the OpenDJ Community Edition
2. Publish the `build/package/OpenDJ-2.6.4/lib/OpenDJ.jar` to your maven repository at the following location;
`org/forgerock/ce/opendj/opendj-server/2.6.4/opendj-server-2.6.4.jar' 
3. Publish the pom.xml found in the OpenDJ CE source code root directory to the following in your maven repository `org/forgerock/ce/opendj/opendj-server/2.6.4/opendj-server-2.6.4.pom`. These are currently available for the released version of the OpenDJ CE version in the ForgeRock community repository ([here](http://maven.forgerock.org/repo/webapp/#/artifacts/browse/tree/General/community/org/forgerock/ce/opendj/opendj-server/2.6.4)) and unless you've made any changes to the ce/2.6.4 tag of OpenDJ CE your OpenAM CE build will pick them up from there. - note that all community edition artifacts have a GroupId of org.forgerock.ce<.blah> rather than org.forgerock<.blah>. This is so that the community edition artifacts can co-exist with older ForgeRock enterprise versions of OpenAM 11.0.3 should they ever meet in a maven repository.
4. Prepare the embedded opendj.zip - this step unpacks the build OpenDJ-2.6.4.zip file produced in step 1, and modifies its contents such that is works as the embedded store. The following steps guide you through that process
5. Copy the built OpenDJ-2.6.4.zip file to the following path in the OpenAM CE code base;
`openam-distribution/src/main/opendj`
6. Unzip the OpenDJ-2.6.4.zip in that directory. This will result in a directory `opendj` to be created.
7. From that directory run the create_opendj_zip.sh passing in the directory in which the unzipped opendj lives, i.e. `./create_opendj_zip.sh opendj`. This will create an `opendj.zip`. This is the version of OpenDJ CE prepared as the embedded version.
8. Copy the created opendj.zip to the following directory (relative to the root OpenAM CE source code directory);
`openam-server-only/binary/opendj.zip` and rebuild OpenAM CE.

Indications that something may have gone wrong....

If when you start up OpenAM CE and go through the configuration you see a message along the lines of;
> Installing OpenAM configuration store in /apps/was/openam/opendsAMSetupServlet.processRequest: error org.opends.server.types.InitializationException: The OpenDJ binary version '<version string + hash>' does not match the installed version '<version string + hash>'. Please run upgrade before continuing 

then the hash of the opendj.jar pulled from your maven repository is different to the opendj.jar that is in the opendj.zip used to build the OpenAM CE version. Something has gone wrong while performing the above steps, or maybe you didn't perform the above steps?