'''Rapid Molecule Classification Based on Structure and Activity'''

MolClass generates computational models from small molecule datasets using structural features identified in hit and non-hit molecules. In contrast to existing experimental resources like PubChem and Chembank, MolClass aims to present the user with a likelihood value for each molecule entry. This creates an activity fingerprint that currently includes models for Ames mutagenicity, blood brain barrier penetration, CaCo2 penetration (derived from ''Hou et al''.), stem cell neurosphere proliferation (derived from Diamandis ''et al''.), Autofluorescence Model (derived from ChemBank data), Flucanozole synergy predictive model (derived from Spitzer ''et al''.) and a toxcicity benchmark.

In addition we uploaded some example datasets from Pubchem to build a P. falicarum sensitivity data model (derived from Yuan ''et al''.) and a Hsp90 co-chaperone disruptor screen. From the NCI funded database ChemBank, we incorporated data from a Cell Cycle Inhibitor, a Beta Cell Transdifferentiation model, Xenopus Actin Polymerization dataset and a Thrombin Acitivity Predictive Model (derived from ChEMBL data).
These and future models can help to guide compound selection for follow up screens and library design. Most computer-aided ventures overlook promiscuous binding to off-target proteins that results in side effects of a drug. Those compounds will be visible in the approach we have taken. We hope that our portlet will help to guide scientists in the systems- and chemical biology community.

== [[Current Datasets in MolClass]] ==
Please follow the link to find a short description of our current 40 model and 7 library datasets.

=== [[Current Datasets in MolClass version 1]] ===

=== [[Current Datasets in MolClass version 1.5]] ===


== MolClass Desrciptors, Features and Machine Learning Algorithms == 

=== Descriptors and Fingerprints ===
===[[CDK Small Molecule Descriptors]]===
Please follow link to find descriptions for 152 chemical properties calculated in MolClass.

=== Machine Learning Algorithms ===

==MolClass REST service==
We implemented a REST for MolClass using OpenTox  API 1.2 ontology. 

===MolClass version 1.62 REST service===
Here are few examples that return data in JSON format:

*'''Return all datasets in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/dataset
*'''Return all dataset 2 in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/dataset/2
*'''Return all compounds in dataset 2 in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/dataset/2/compounds
*'''Return compound ID 1 in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/1
*'''Return compound with smiles NCCCNCCSP(=O)(O)O in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/NCCCNCCSP(=O)(O)O
*'''Return structural fingerprint for NCCCNCCSP(=O)(O)O in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/NCCCNCCSP(=O)(O)O/structurefingerprint
*'''Return property fingerprint for NCCCNCCSP(=O)(O)O or molecule id in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/8/propertyfingerprint
*'''Return MolClass Model fingerprint for NCCCNCCSP(=O)(O)O or molecule id in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/10/modelfingerprint
*'''Return compound with name Amifostine in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/Aspirin
*'''Return compound with InChI-Key in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/JKOQGQFVAUAYPM-UHFFFAOYSA-N
*'''Important note:''' replace '/' within InChI with '_' e.g. InChI=1S/C2H5NO3/c3-6-1-2(4)5/h1,3H2,(H,4,5)
**'''Return compound with InChI-Key in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/InChI=1S_C2H5NO3_c3-6-1-2(4)5_h1,3H2,(H,4,5)
*'''Return compound ID 6 with model predictions of activity:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/compound/6/models
*'''Return all models in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass/api/model

If you would like to link your compounds of interest to our html output you can use molecule_detail.php with the compound parameter:

* http://sysbiolab.bio.ed.ac.uk/molclass/molecule_detail.php?compound=Aspirin
* http://sysbiolab.bio.ed.ac.uk/molclass/molecule_detail.php?compound=NCCCNCCSP(=O)(O)O
* '''Important note:''' replace '/' within InChI with '_' e.g. InChI=1S/C2H5NO3/c3-6-1-2(4)5/h1,3H2,(H,4,5)
* http://sysbiolab.bio.ed.ac.uk/molclass/molecule_detail.php?compound=InChI=1S_C2H5NO3_c3-6-1-2(4)5_h1,3H2,(H,4,5)

===MolClass version 1 REST service===
Here are few examples that return data in JSON format:

*'''Return all datasets in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/dataset
*'''Return all dataset 2 in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/dataset/2
*'''Return all compounds in dataset 2 in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/dataset/2/compounds
*'''Return compound ID 1 in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/compound/1
*'''Return compound with smiles NCCCNCCSP(=O)(O)O in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/compound/NCCCNCCSP(=O)(O)O
*'''Return compound with name Amifostine in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/compound/Aspirin
*'''Return compound with InChI-Key in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/compound/JKOQGQFVAUAYPM-UHFFFAOYSA-N
*'''Important note:''' replace '/' within InChI with '_' e.g. InChI=1S/C2H5NO3/c3-6-1-2(4)5/h1,3H2,(H,4,5)
**'''Return compound with InChI-Key in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/compound/InChI=1S_C2H5NO3_c3-6-1-2(4)5_h1,3H2,(H,4,5)
*'''Return compound ID 6 with model predictions of activity:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/compound/6/models
*'''Return all models in MolClass:''' http://sysbiolab.bio.ed.ac.uk/molclass_myed/api/model

If you would like to link your compounds of interest to our html output you can use molecule_detail.php with the compound parameter:

* http://sysbiolab.bio.ed.ac.uk/molclass_myed/molecule_detail.php?compound=Aspirin
* http://sysbiolab.bio.ed.ac.uk/molclass_myed/molecule_detail.php?compound=NCCCNCCSP(=O)(O)O
* '''Important note:''' replace '/' within InChI with '_' e.g. InChI=1S/C2H5NO3/c3-6-1-2(4)5/h1,3H2,(H,4,5)
* http://sysbiolab.bio.ed.ac.uk/molclass_myed/molecule_detail.php?compound=InChI=1S_C2H5NO3_c3-6-1-2(4)5_h1,3H2,(H,4,5)

==Frequently Asked Questions==

'''Why do I have to register to upload a dataset?'''

Users wishing to upload data and generate models have to generate a login to assure that datasets can be assigned to users to ensure quality of datasets uploaded and to be able to offer help in case of processing errors. Further, the calculations may take few days depending on the size of the submission and on the number of models being used. Upon completion of model generation, the user will be notified by email.

'''How many parameters should I use to generate a machine learning model? Which model would you recommend to use?'''

For small molecule sets with less than 100 molecules we suggest to use either the descriptors or structural features as input parameters. Further, the type of learner influences the bias of the learner. From our experiences, RandomForest is the most robust according to feature space followed by implemented support vector machine algorithms (LibSVM and SMO). All others perform reasonably well, occasionally J48, Naive Bayes tend to 'overlearn' the datasets.

'''My dataset has very few active molecules and many inactive ones. How can I build a balanced learner?'''

MolClass tolerates a maximum class imbalance ratio of 1:10 to build reliable models. Imbalances beyond that level will be subsampled to build a predictive model. 

'''What is a good dataset size and what is the maximum I can submit?'''

We recommend that users submit, if possible, datasets of a few thousand molecules. The maximum single dataset submission size is currently limited to 20,000 molecules.

'''I have screened a vendor library designed for a few protein targets. Can I still build a model?'''

The diversity of a library plays a major role for model quality since a probabilistic space directly depends on the given sample set. If a model has been learned from a focused chemical library, the descriptor space and chemical feature space will be very limited. Therefore the likelihood values for these molecules in a different model tend to be small because of additional features that were represented in the dataset that the model is based on. If this scenario applies to a majority of likelihood values across several datasets in MolClass it suggests that the model providing the values has low predictive power.

'''How can the likelihoods be interpreted?'''

The likelihood score is the logarithm of the odds-ratio of being in class A versus class B. Most of current models in MolClass consider class A or class B as active versus inactive. For those models, the class tags used are either active versus inactive or an activity description versus mutual description. A few of the models represent small molecule activities as inhibitors (class A) and activators (class B) or ''vice versa''. In those cases, a likelihood close to zero suggests inactivity. 

'''Where do the probabilities come from for non-probabilistic learners like decision trees?'''

Non-probabilistic approaches like tree and rule learners can use the frequency of observed class values occurring at the leaves/antecedents of the tree/rules to obtain probabilities. Weka uses a linear regression model to provide probabilities for the SVM's

'''If I use several classification algorithms can I somehow combine them?'''

Currently, the method only allows separate (independent) model submissions. Those will generate model-specific likelihoods. Users can decide if they want to weigh these likelihoods to calculate an overall score or if they prefer a vote based on cutoffs.

'''How many molecules and models can MolClass handle?'''

MolClass has no limit regarding the size of datasets and the number models it can process. The computational complexity is ''O''('''d'''*'''m''') where '''d''' are datasets and '''m''' the models. Currently, the total storage space is limited to 1TB and the maximum storage per model is limited to 750MB. For performance reasons the maximum dataset submission size is currently limited to 20,000 molecules.

'''Can I upload all PubChem Bioassays into MolClass?'''

The majority of bio-assays in PubChem are small submission datasets from ChEMBL containing less than 10 molecules from small scale/targeted studies against
specific targets. PubChem's Bioassay repository has about 200 datasets that we consider to be 'learnable' based on the size and hit and non-hit ratio. Since we submitted this publication, we have identified 30 new 'learnable' datasets in PubChem and we are currently adding those to MolClass. Furthermore, a large number of datasets in PubChem Bioassay are extremely imbalanced. For example, the data set with [http://pubchem.ncbi.nlm.nih.gov/assay/assay.cgi?aid=488975 AID 488975] has 2634 hits discovered in a screen that contained a total of 303,873 molecules. Those data sets need to be subsampled using diversity measures to reduce the non-active class while conserving structural diversity. We will continually upload 'learnable' datasets from PubChem, Chembank and ChEMBL for target-specific models to improve MolClass over time. Further, we will add novel libraries and screening collections used in the scientific environment to cover chemical space that can be experimentally sampled.

'''How does the tool relate to other approaches like OpenTox or AMBIT services?'''

OpenTox  is a 'consortium to build an interoperable predictive toxicology framework which may be used as an enabling platform for the creation of predictive toxicology applications'. OpenTox aim is tailored towards the new European regulation on chemicals and their safe use, called REACH (Registration, Evaluation, Authorisation and restriction of Chemicals). 
AMBIT is a REST service that provides access to models in the OpenTox framework which currently include SMARTCyp, CramerRules, Skin Irritation, Eye Irritation, Verhaar scheme (modified) for predicting toxicity mode of action, DSSTox Carcinogenic Potency,MLR model for caco2 and ECOSAR LC50 fish. MolClass is a tool that can contribute new models to the OpenTox framework through our REST service. Furthermore, MolClass can be useful for specific projects in any area of biomedical research, i.e. the tool is not just focused on human and environmental toxicity.

==[[Molclass Database Structure]]==
Database Structure of MolClass.

== Current Implementation ==
The virtual machine uses Ubuntu 12.04. The current software works with MySQL 5.5, Apache 2.2 and PHP 5.4. MolClass relies heavily on JAVA, we recommend to install SUN (well now Oracle) Java JDK 7_u40 as there might be issues with the Open source Java packages like OpenJDK. MolClass latest version 1.5 uses CDK 1.4.18 and Weka 3.7.5

MolClass has been tested with several Fedora versions. This installation guide has been aimed to work on a pristine server version of Ubuntu 12.04.3 LTS and Fedora 16. Currently we are testing Ubuntu 14.04 LTS and Java 8_u05.

== Hardware Requirements ==

Minimum requirements are 2GB of memory and 20GB of storage space to use the virtual machine. We recommend 32GB of memory and 64GB of storage to build models with more then 20000 molecules. The calculation of descriptors is threaded and can be distributed to multiple threads per core. Most memory is used to train and test the models. If the memory is limited we recommend to use less descriptors and memory efficient learners like Naive Bayes, J48, Decision stump or Random Forest. The rule of thumb is that for every 1000 molecules approximately 1GB of memory is needed.

== Installation Guide ==

To run MolClass on your server has to provide a LAMP environment and we recommend to follow those installation steps below.

* '''Please visit Java website to download Java''' JDK/JRE version 7 (TM) Runtime Environment 6 and 7 work for us. Find a JAVA installation guide for your system search for ''Ubuntu Java Installation Guide''. Below is an example installation with JDK 7u40:
   http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
Download file:
   tar -xvf jdk-7u40-linux-x64.tar.gz
Create installation folder:
   mkdir /usr/local/java
Edit profile:
   sudo vim /etc/profile
Add lines:   
   CLASSPATH=$CLASSPATH:MolClass.jar:./lib/*
   JAVA_HOME=/usr/local/java/jdk1.7.0_40
   PATH=$PATH:$HOME/bin:$JAVA_HOME/bin
   export JAVA_HOME
   export PATH
   export CLASSPATH
Link java in your system: 
 sudo update-alternatives --install "/usr/bin/java" "java" "/usr/local/java/jdk1.7.0_40/bin/java" 1

* '''Install Sendmail''' via yum (Fedora) or apt-get (Ubuntu)
   > sudo yum install sendmail.
* '''Install MySQL''' and MolClass database.
** Adjust the MySQL server config my.cnf. This setting wont need as much space with the new version of MolClass but is advised to be set to allow compatibility with models created before version 1.5. 
 max_allowed_packet = 640M.  
** This command should create a Molclass database for you:   
   gunzip -c ./MySQL/molclass_v1.5_ds16_with16models.sql.gz | mysql -h localhost -u xyz -pXYZ
** This command should create a Mediawiki database for you that documents MolClass and describes models and parameters. Please download our precompiled wiki with MolClass (Mediawiki version 1.21.2) from our website.
   gunzip -c ./MySQL/wiki_docu_v1u5.sql.gz | mysql -h localhost -u xyz -pXYZ

** Execute SQL code to create a DB user for molclass eg:
   GRANT SELECT, INSERT, UPDATE, DELETE, ALTER, INDEX, CREATE, LOCK TABLES ON 
        molclass.* TO 'molclass'@'%' IDENTIFIED BY 'YCuRzNoe';

*'''Modify Apache Settings'''
Add lines in Ubuntu: /etc/apache2/apache2.conf. Add lines in Fedora /etc/httpd/httpd.conf
 <Files ~ "\.xml">
   Order allow,deny
   Deny from all
 </Files>
 <Files ~ "~">
  Order allow,deny
  Deny from all
 </Files>
 <Files ~ "\.log">
   Order allow,deny
   Deny from all
 </Files>

*'''Install PHP and PEAR''' in fedora 'sudo yum install php' will do, use google to find a guide for your system.
   sudo apt-get install php5
   sudo apt-get install php-pear* libmysql* expat-perl*
   sudo apt-get install php5-gd

*'''Install the additional PHP Pear packages''' needed for the web interface:
   sudo pear channel-update pear.php.net
   sudo pear install channel://pear.php.net/Validate-0.8.5
   sudo pear install Auth
   sudo pear install Cache
   sudo pear install Config
   sudo pear install DB
   sudo pear install DB_DataObject
   sudo pear install DB_Table
   sudo pear install Date
   sudo pear install HTML_CSS         
   sudo pear install HTML_Common
   sudo pear install HTML_Javascript
   sudo pear install channel://pear.php.net/HTML_Page-2.0.0RC2  
   sudo pear install channel://pear.php.net/HTML_Page2-0.6.3
   sudo pear install HTML_QuickForm 
   sudo pear install HTML_Table     
   sudo pear install HTTP_Request   
   sudo pear install MDB
   sudo pear install MDB2
   sudo pear install MDB2_Driver_mysql
   sudo pear install MDB2_Driver_mysqli
   sudo pear install Mail
   sudo pear install Mail_Mime
   sudo pear install Net_URL                                   
   sudo pear install Net_URL2                                  
   sudo pear install PEAR  
   sudo pear install Pager
   sudo pear install XML_Parser                                
   sudo pear install XML_RPC       
   sudo pear install XML_RSS      
   sudo pear install XML_Util
   sudo pear install Structures_Graph 
   sudo pear install Text_Password                          
   sudo pear channel-discover phpsavant.com
   sudo pear install savant/Savant3  
   sudo pear install channel://pear.php.net/OLE-1.0.0RC2
   sudo pear install channel://pear.php.net/Spreadsheet_Excel_Writer-0.9.3
   # you need to replace the lines (Ubuntu 14.04 LTS) at 2489,2490
   #<             $string=$header.$data;
   #<             $this->_append(&$string, true);
   # with the line:
   #>             $this->_append($header.$data, true);  
   sudo pear install channel://pear.php.net/Structures_DataGrid-0.9.3 --alldeps
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_Array-0.2.0dev1
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_CSV-0.1.6
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_DB-0.1.1
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_DBQuery-0.1.1   
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_DBTable-0.1.7    
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_DataObject-0.2.2dev1
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_MDB2-0.1.11     
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_RSS-0.1.1   
   sudo pear install channel://pear.php.net/Structures_DataGrid_DataSource_XML-0.2.1dev1      
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_CSV-0.1.5dev1    
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_HTMLTable-0.1.6     
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_Pager-0.1.3
   sudo pear install Structures_DataGrid_Renderer_Smarty  
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_Smarty-0.1.5
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_Console-0.1.1
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_HTMLSortForm-0.1.3
   sudo pear install Structures_DataGrid_Renderer_XLS  
   sudo pear install channel://pear.php.net/Structures_DataGrid_Renderer_XLS-0.1.3

* '''Install Perl and Perl Packages'''. In Fedora run: ''sudo yum install perl'' in Ubuntu you might need to install ''apt-get install libmysql* expat-perl*'' 
** needed for CPAN installation
    sudo apt-get install unzip
    sudo apt-get install makepatch
** CPAN update and packages for MolClass perl scripts
    sudo perl -MCPAN -e shell
    install Bundle::CPAN
    reload CPAN
    sudo cpan -i DBI
    sudo cpan -i DBD::mysql
    sudo cpan -i XML::Parser
    sudo cpan -i XML::Simple

*'''Extract MolClass.tar.gz to your webfolder'''
   
   /var/www/html/molclass or ~USER/public_html/molclass

*'''copy directories to specific locations outside of MolClass folder''' 
** a BUG in Weka 3.7.5 does not allow to set database prop variable, we need to place to a predefined place:
   cd ./tools
**if you are using the ~/public_html:
   sudo cp -a wekafiles ~/
**if you are using the main apache webroot:
   sudo cp -a wekafiles/ /var/www/
   
**for Ubuntu:
   sudo chgrp www-data /var/www/wekafiles -R
**for Fedora:
   sudo chgrp apache /var/www/wekafiles/ -R
   
**a hardcoded restriction in a commercial InChi package (extension of cdk 1.5) makes those lines/files important to place:

   cd ./tools
   cp -a .jnati/ ~/
   sudo cp -a .jnati/ /var/www/
**for Ubuntu:
   sudo chgrp www-data /var/www/.jnati -R
**for Fedora
   sudo chgrp apache /var/www/.jnati -R

*'''Adjust Molclass folder settings''' In Ubuntu the apache2 users is www-data in Fedora its apache. Please change accordingly. user needs to be replaced by your user to make it easier to edit files.

   cd molclass_folder
**for Ubuntu:
   sudo chown user:www-data . -R
   sudo chown user:www-data ./cache -R 
   sudo chown user:www-data ./uploads -R
   sudo chown www-data:www-data ./log -R

**for Fedora
   sudo chown user:apache . -R
   sudo chown user:apache ./cache -R 
   sudo chown user:apache ./uploads -R
   sudo chown apache:apache ./log -R


** for Fedora and Ubuntu 14.04 LTS (for 12.04 remove /html/)
   sudo chmod g+w ./cache -R 
   sudo chmod g+w ./uploads -R
   sudo chmod u+x /var/www/html/molclass/tools/MarvinBeans/bin/molconvert
   sudo chmod g+x /var/www/html/molclass/tools/MarvinBeans/bin/molconvert

*'''Edit the molclass config file in the main folder'''
   
   ./molclass.conf.xml
    <dsn>mysqli://molclassuser:YCBuR@yourserver.org/molclass</dsn>
    <!-- General DB INFO -->
        <database>molclass_ed</database>
        <hostname>prohits.bio.ed.ac.uk</hostname>
        <rw_user>molclassuser</rw_user>
        <rw_password>YCBuRzNb</rw_password>
        <ro_user>molclassuser</ro_user>
        <ro_password>YCBuRzNb</ro_password>
     <!-- PHP parameters -->
        <www_server>http://yourserver.org/</www_server>
        <website>http://yourserver.org/molclass</website>
        <url>tyerslab.bio.ed.ac.uk/molclass</url>
        <molclassemail>MolClass@yourserver</molclassemail>
     <!-- Global_Design_Parameters -->      
        <tool_mol2png_application>/var/www/molclass/tools/MarvinBeans/bin/molconvert</tool_mol2png_application>

**Either copy files or set full path to those two tools:
        sudo cp ./tool/checkmol /usr/local/bin        
        <CHECKMOL>/usr/local/bin/checkmol</CHECKMOL>
        sudo cp ./tool/matchmol /usr/local/bin        
        <MATCHMOL>/usr/local/bin/matchmol</MATCHMOL>

ChemAxon http://www.chemaxon.com/ provides free academic licenses for its software tools. You will need MarvinBeans only to visualize molecules. There is some open source code for molecule image creation in ./tools/smi2png_modified.py in case you would like to use that one instead.

*'''Setup the REST service:''' 
 sudo a2enmod rewrite
**add lines below in ''/etc/httpd/httpd.conf'' (Fedora):

 <IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
 </IfModule>
 <Directory /var/www/html/molclass/api>
    AllowOverride ALL
    Options MultiViews Indexes FollowSymLinks
 </Directory>

**add lines in ''vim /etc/apache2/apache2.conf'' (Ubuntu 14.04 LTS - remove 'html' for 12.04):

 <IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
 </IfModule>
 <Directory /var/www/html/molclass/api>
    AllowOverride ALL
    Options MultiViews Indexes FollowSymLinks
 </Directory>

** possibly edit the .htaccess file in the rest api folder
Some hosts may require you to use the `RewriteBase` directive. If you need to use the `RewriteBase` directive, it should be the absolute physical path to the directory that contains this htaccess file.
 # RewriteBase /
 RewriteEngine On
 RewriteCond %{REQUEST_FILENAME} !-f
 RewriteRule ^(.*)$ index.php [QSA,L]

**restart web service ''sudo service httpd restart'' (Fedora) or ''sudo service apache2 restart'' (Ubuntu)

*'''test MolClass REST service'''
 curl -i -X GET http://localhost/molclass/api/dataset
 curl -i -X GET http://localhost/molclass/api/dataset/2
 curl -i -X GET http://localhost/molclass/api/dataset/2/compounds
 curl -i -X GET http://localhost/molclass/api/compound/1
 curl -i -X GET http://localhost/molclass/api/compound/1
 curl -i -X GET http://localhost/molclass/api/compound/'NCCCNCCSP(=O)(O)O'
 curl -i -X GET http://localhost/molclass/api/compound/'Amifostine'
 curl -i -X GET http://localhost/molclass/api/compound/'JKOQGQFVAUAYPM-UHFFFAOYSA-N'

*'''Start fast structure search service'''
To use fast search with each start please copy cron_MolClass.sh to /usr/bin and add a line this line ''usr/bin/cron_MolClass.sh'' to  /etc/rc.local. For a manual startup please run:
 nohup /var/www/html/molclass/tools/cmmmsrv &
 cd molclass_folder
 perl tools/cp2mem.pl

*'''Install R and core packages'''
  sudo apt-get install graphicsmagick-imagemagick-compat
  sudo apt-get install r-cran-*
  sudo R
  install.packages("DAAG")
*'''To upgrade to R 3.0.2 (Ubuntu)'''
Add the CRAN repository to end of ''/etc/apt/sources.list'':
 deb http://cran.r-project.org/bin/linux/ubuntu precise/
 sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9
 sudo apt-get update
 sudo apt-get install r-base r-base-dev
 sudo apt-get upgrade
 sudo R
 install.packages('DBI')
 install.packages('RMySQL')
 install.packages("DAAG")
 q()

*'''For Ubuntu 12.04 R packages have to be installed for user www-data''' 
  sudo mkdir /var/www/R
  sudo chown www-data /var/www/R -R
  sudo su
  su www-data
  R
  install.packages("DAAG")
  q()

** test commandline:
 R CMD BATCH ./R/MolClassDistribution.R

*'''Try MolClass in browser'''
Visit the MolClass website if pages are properly displayed. Test the structure search. Let us know how it worked out for you. In case there are problems please check the troubleshoot part.

== Troubleshoot and Debug in case of problems==

If you have issues after following the installation procedure. Please do not hesitate to let us know. To speed up the process of fixing the issue we need executing php file (or hyperlink text field at the top of your browser) plus the output returned. In case you are running your own server please execute the PHP file at the command line eg: ''php /home/user/public_html/molclass/view_details.php''

If for any reason MolClass computations related to structure upload and model building fail, you can explore the log files in /var/www/molclass/log/ for details. The files are accumulative, the latest errors are at the end of files. In case it is not clear what is going wrong please send us the output file. To test/ rerun failed computations you can run them on the command line:

*If fingerprints are not calculated:
    java -jar MolClass.jar:lib/* Fingerprinter _Batch_ID_
*If a smiles and inchikeys are not generated:
    java -jar MolClass.jar InChiGenerator _Batch_ID_
*If a smiles and Murcko fragments are not calculated:
    java -jar MolClass.jar MurckoFragments _Batch_ID_
*If a Tanimoto similarities for ECFP and Klekota-Roth fingerprints are not calculated:
    java -jar MolClass.jar Similarity _Batch_ID_
*If a model has not been build:
    java -jar MolClass.jar ModelBuilder _Model_ID_
*If a Prediction has not been calculated:
    java -jar MolClass.jar Predictor _Prediction_ID_
*If descriptors are not calculated:
    java -cp lib/cdk-1.4.18.jar:MolClass.jar  descriptors.AutomaticCalcDriver 1

You may have to include the jar files to the class path variable as shown below: 
  java -cp lib/cdk-1.4.18.jar:lib/weka2.jar:lib/libsvm.jar:lib/hiddenNaiveBayes.jar:lib/mysql-connector-java-5.1.17-bin.jar:MolClass.jar  nick.test.Predictor
  java -cp lib/cdk-1.4.18.jar:lib/weka2.jar:lib/libsvm.jar:lib/hiddenNaiveBayes.jar:lib/mysql-connector-java-5.1.17-bin.jar:MolClass.jar  nick.test.ModelBuilder

=== Known Bugs and Limitations===

* Smote can not deal with a numeric class variable make sure you use character string strings like ''active'' and ''non-active'' (workaround: change MySQL data column to varchar)
* If the class path is not set properly the java cmd execution for ModelBuilder returns 'ClassPath ( size : 1):'
* In the latest version of chrome there are some CSS style errors that will need to be addressed (July 2015)

* java.lang.OutOfMemoryError: Java heap space with Mitochondrial Fusion dataset and MCAT/Ensemble learning
* java.lang.OutOfMemoryError: GC overhead limit exceeded with Canadian Compound Collection Part I dataset MCAT/Ensemble learning
** -Xmx28G -XX:-UseGCOverheadLimit

== Useful Online Resources ==
* WEKA API: http://weka.sourceforge.net/doc.dev/
* CDK Documentation/API: http://sourceforge.net/apps/mediawiki/cdk/index.php?title=Documentation#Documentation_of_the_Java_API
* WEKA Documentation: http://sourceforge.net/projects/weka/files/documentation/3.7.x/WekaManual-3-7-5.pdf/download
* Introduction to fingerprints and virtual screening http://rguha.wordpress.com/2008/10/11/do-the-cdk-fingerprints-work/

