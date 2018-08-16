1. Git clone Galaxy by following instructions [here](https://galaxyproject.org/admin/get-galaxy/).
2. cd </path/to/galaxy>
3. Configure Galaxy (config/galaxy.yml) with settings below:
   1. admin_users: <your_email_id>
   2. conda_prefix: </valid/path/>
   3. conda_auto_install: true
   4. conda_auto_init: true
4. Run Galaxy:
    `sh run.sh`
5. Register and login with your admin email id used in config/galaxy.yml as below:
![register](images/register.png)
6. Go to the Admin tab on the top panel
7. Select Install new tools and select Galaxy Tool Shed
![new_tools](images/new_tools.png)
8. Search for ctat_fusion_inspector and install it
![install_fi](images/install_fusion_inspector.png)
9. Similarly install ctat_genome_resource_libs_data_manager
![search_dm](images/search_ctat_dm.png)
10. Next download to ctat_genome_resource_libs_data_manager on your server/machine, click on Local Data (under Admin Tab). Under Data Manager Tools select ctat_genome_resource_libs_data_manager and fill the form as below (this may take a while):
![local_data](images/local_data.png)
![ctat_dm](images/ctat_data_manager.png)
11. If install and download was a success then upload a right and left fastq files using the Get Data tool. Some test data is available [here](https://github.com/FusionInspector/FusionInspector/tree/master/test).
12. Run the Fusion Inspector tool, leave all settings to default and select required genome.
![fi_form](images/fusion_inspector_form.png) 
13. In the right side history panel you will notice among other outputs, a web report. Click on eye button to view the report. 