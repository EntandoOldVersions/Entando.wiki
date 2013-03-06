# Entando – Upgrade from 2.4.0 to 3.0.0

***Step-by-step guide to upgrade your existing 2.4.x installation to 3.0.0***


## Introduction


The purpose of this document is to provide all the information needed in order to upgrade your installation of Entando 2.4.0 (or 2.4.0.1) to Entando 3.0.0

### Target Audience

This document is intended for system administrators who want to upgrade Entando installations.

### Prerequisites

In order to take maximum advantage from the present document, it is necessary to have basic knowledge about Apache Tomcat servlet container and the PosgreSQL or MySQL DBMS.

## Upgrade


### Concepts


This document is a step by step guide to update a base version of Entando 2.4.0 to the latest 3.0.0. Is a responsibility of the developers or the syste administrators to port custom developments to the new portal.

Both version are managed with Maven so we are going to take advantage of its characteristics to make the transition process as smooth as possible; basically we are going to a) instantiate a new portal based on the latest version available b) make porting of the layout, showlets and models to the new portal. In other words we are about to create a new Entando portal with the look of the old version.

### Upgrading to Entando 3.0.0


For the purpose of the current documents we refer to **myPortal** as your existing installation of Entando 2.4.0 in a way that the databases used by such application are `myPortalPort` and `myPortalServ`.

With **oldPortal** and **newPortal** we intend the existing installation of myPortal and the new Entando 3.0 project we are going to create, respectively.

These two installations are going to share the same artifact ID so that **newPortal** is ready to use the existing databases.

Please note that this document refers to the upgrade from Entando 2.4.0 to 3.0.0 only: to update older versions please refer to the proper documentation to make incremental upgrade(s) until the version 2.4.0.
Furthermore, for the purpose of the current document we refer to both Entando versions 2.4.0 and 2.4.0.1 indistinctly.

Except when otherwise specified, the word **system** always refers to your Entando installation and not the underlying operating system. Before proceeding with the installation process you are *strongly* advised to make a full backup of both the system database and the installation directory.


Note: please make sure that the servlet container is not running.


1.  create a new project, in a directory of choice but different from the one where *myPortal* resides, with the same artifact ID name of the portal we are going to upgrade.

    This is typically done with the Maven command `mvn archetype:generate`; when asked for the name of the artifact type the same name of **myPortal**, in this case.

    _Do not restore the database! We are going to update the database tables manually._

    Optionally Entando can be downloaded from [our Github page](https://github.com/entando). For further information consult the [community wiki](https://github.com/entando/Entando/wiki).

2.  copy the content of the folder *oldPortal/src/main/webapp/WEB-INF/aps/jsp/models* into  *newPortal/src/main/webapp/WEB-INF/aps/jsp/models*

3.  copy the content of the folder *oldPortal/src/main/webapp/WEB-INF/aps/jsp/showlets* into *newPortal/src/main/webapp/WEB-INF/aps/jsp/showlets*

4.  copy the content of the directory *oldPortal/src/main/webapp/resources/static* into *newPortal/src/main/webapp/resources/static*

5.  update the system database with the scripts provided below.

    **PostgreSQL – \*Port** database

    ```sql
        UPDATE showletcatalog SET parameters = '<config>
          <parameter name="contentType">Content Type (mandatory)</parameter>
          <parameter name="modelId">Content Model</parameter>
          <parameter name="userFilters">Front-End user filter options</parameter>
          <parameter name="category">Content Category **deprecated**</parameter>
          <parameter name="categories">Content Category codes (comma separeted)</parameter>
                <parameter name="orClauseCategoryFilter" />
          <parameter name="maxElemForItem">Contents for each page</parameter>
          <parameter name="filters" />
          <parameter name="title_{lang}">Showlet Title in lang {lang}</parameter>
          <parameter name="pageLink">The code of the Page to link</parameter>
          <parameter name="linkDescr_{lang}">Link description in lang {lang}</parameter>
          <action name="listViewerConfig"/>
        </config>' WHERE code = 'content_viewer_list';

        INSERT INTO showletcatalog (code, titles, parameters, plugincode, parenttypecode, defaultconfig, locked, maingroup) VALUES ('entando_apis', '<?xml version="1.0" encoding="UTF-8"?>
        <properties>
        <property key="en">APIs</property>
        <property key="it">APIs</property>
        </properties>
        ', NULL, NULL, 'formAction', '<?xml version="1.0" encoding="UTF-8"?>
        <properties>
        <property key="actionPath">/ExtStr2/do/Front/Api/Resource/list.action</property>
        </properties>
        ', 1, 'free');


       
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCES', 'it', 'Risorse API');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCES', 'en', 'API Resources');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_ERROR', 'it', 'Errore');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_ERROR', 'en', 'Errors');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE', 'it', 'Risorsa');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE', 'en', 'Resource');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_DESCRIPTION', 'it', 'Descrizione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_DESCRIPTION', 'en', 'Description');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_DETAILS', 'it', 'Vai al dettaglio');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_DETAILS', 'en', 'Go to details');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_OFF', 'it', 'Non Attivo');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_OFF', 'en', 'Not Active');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_FREE', 'it', 'Attivo, Accesso Libero');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_FREE', 'en', 'Active, Free Access');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_AUTH', 'it', 'Attivo, Utenti Registrati');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_AUTH', 'en', 'Active, Registered Users');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_LOCK', 'it', 'Metodo Attivo, Utenti Registrati con Autorizzazione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_LOCK', 'en', 'Active, Registered Users with Permission');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_NA', 'it', 'Metodo Non Disponibile');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_NA', 'en', 'Method Not Available');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_NO_RESOURCES', 'it', 'Non ci sono Risorse API disponibili.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_NO_RESOURCES', 'en', 'No API Resources available at the moment.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_TABLE_SUMMARY', 'it', 'La tabella elenaca le Risorse API disponibile nel sistema. Nome della risorsa, la sua descrizione e lo stato di ciascun metodo.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_TABLE_SUMMARY', 'en', 'The table lists the API Resources available in the system. Method name, description, group and the status of each method.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAME', 'it', 'Nome');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAME', 'en', 'Name');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAMESPACE', 'it', 'Namespace');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAMESPACE', 'en', 'Namespace');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_SOURCE', 'it', 'Sorgente');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_SOURCE', 'en', 'Source');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_URI', 'it', 'URI');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_URI', 'en', 'URI');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION', 'it', 'Estensione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION', 'en', 'Extension');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION_NOTE', 'it', '''.xml'' per la risposta in formato xml e ''.json'' per la risposta in formato json.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION_NOTE', 'en', '''.xml'' for response in xml format and ''.json'' for json.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_KO', 'it', 'Non disponibile');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_KO', 'en', 'Not available');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD', 'it', 'Metodo');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD', 'en', 'Method');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_OK', 'it', 'Disponibile');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_OK', 'en', 'Available');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTHORIZATION', 'it', 'Autorizzazione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTHORIZATION', 'en', 'Authorization');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_FREE', 'it', 'Nessuna, questo metodo è pubblico');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_FREE', 'en', 'None, this method is public');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_WITH_PERM', 'it', 'Utenti registrati con permesso');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_WITH_PERM', 'en', 'Registered users with permission');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_SIMPLE', 'it', 'Utenti registrati');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_SIMPLE', 'en', 'Registered users');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMAS', 'it', 'Schema XML');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMAS', 'en', 'XML Schemas');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_REQ', 'it', 'Richiesta');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_REQ', 'en', 'Request');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_RESP', 'it', 'Risposta');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_RESP', 'en', 'Response');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_PARAMS_SUMM', 'it', 'Questa tabella mostra i parametri per la richiesta del metodo. Per ciascuno di essi ci sono tre colonne: il nome del parametro, la descrizione del parametro e l''indicazione di obbligatorietà.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_PARAMS_SUMM', 'en', 'This table shows the request parameters for this method. For each of them there are three columns: the parameter name, the parameter description and whether if it''s mandatory or not.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_REQUEST_PARAMS', 'it', 'Parametri');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_REQUEST_PARAMS', 'en', 'Parameters');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_NAME', 'it', 'Nome');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_NAME', 'en', 'Name');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_DESCRIPTION', 'it', 'Descrizione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_DESCRIPTION', 'en', 'Description');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_REQUIRED', 'it', 'Obbligatorio');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_REQUIRED', 'en', 'Mandatory');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('YES', 'it', 'Si');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('YES', 'en', 'Yes');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('NO', 'it', 'No');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('NO', 'en', 'No');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_LIST', 'it', 'Lista delle Risorse API');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_LIST', 'en', 'API Resource List');
    ```

    **PostgreSQL - \*Serv** database


    ```sql
        CREATE TABLE api_oauth_consumers
        (
          consumerkey character varying(100) NOT NULL,
          consumersecret character varying(100) NOT NULL,
          description character varying(500) NOT NULL,
          callbackurl character varying(500),
          expirationdate date,
          CONSTRAINT api_oauth_consumers_pkey PRIMARY KEY (consumerkey)
        );

        CREATE TABLE api_oauth_tokens
        (
          accesstoken character(100) NOT NULL,
          tokensecret character varying(100) NOT NULL,
          consumerkey character varying(100) NOT NULL,
          lastaccess date NOT NULL,
          username character varying(40) NOT NULL,
          CONSTRAINT api_oauth_tokens_pkey PRIMARY KEY (accesstoken)
        );


        ALTER TABLE apicatalog_status RENAME method TO resource;
        ALTER TABLE apicatalog_status ADD COLUMN httpmethod character varying(6);
        UPDATE apicatalog_status SET httpmethod = 'GET';
        ALTER TABLE apicatalog_status ALTER COLUMN httpmethod SET NOT NULL;
        ALTER TABLE apicatalog_status ADD COLUMN isactive_temp smallint;
        UPDATE apicatalog_status SET isactive_temp = isactive;
        ALTER TABLE apicatalog_status DROP COLUMN isactive;
        ALTER TABLE apicatalog_status RENAME isactive_temp TO isactive;
        ALTER TABLE apicatalog_status DROP CONSTRAINT apicatalog_status_pkey;
        ALTER TABLE apicatalog_status
          ADD CONSTRAINT apicatalog_status_pkey PRIMARY KEY(resource, httpmethod);
        ALTER TABLE apicatalog_status ADD COLUMN authenticationrequired smallint;
        ALTER TABLE apicatalog_status ADD COLUMN authorizationrequired character varying(100);

        ALTER TABLE apicatalog_status RENAME TO apicatalog_methods;

        ALTER TABLE apicatalog_services RENAME parentapi TO resource;
    ```



    **MySQL - \*Port** database


    ```sql
        UPDATE showletcatalog SET parameters = '<config>
            <parameter name="contentType">Content Type (mandatory)</parameter>
            <parameter name="modelId">Content Model</parameter>
            <parameter name="userFilters">Front-End user filter options</parameter>
            <parameter name="category">Content Category **deprecated**</parameter>
            <parameter name="categories">Content Category codes (comma separeted)</parameter>
                <parameter name="orClauseCategoryFilter" />
            <parameter name="maxElemForItem">Contents for each page</parameter>
            <parameter name="filters" />
            <parameter name="title_{lang}">Showlet Title in lang {lang}</parameter>
            <parameter name="pageLink">The code of the Page to link</parameter>
            <parameter name="linkDescr_{lang}">Link description in lang {lang}</parameter>
            <action name="listViewerConfig"/>
        </config>' WHERE code = 'content_viewer_list';

        INSERT INTO showletcatalog (code, titles, parameters, plugincode, parenttypecode, defaultconfig, locked, maingroup) VALUES ('entando_apis', '<?xml version="1.0" encoding="UTF-8"?>
        <properties>
        <property key="en">APIs</property>
        <property key="it">APIs</property>
        </properties>
        ', NULL, NULL, 'formAction', '<?xml version="1.0" encoding="UTF-8"?>
        <properties>
        <property key="actionPath">/ExtStr2/do/Front/Api/Resource/list.action</property>
        </properties>
        ', 1, 'free');


        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCES', 'it', 'Risorse API');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCES', 'en', 'API Resources');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_ERROR', 'it', 'Errore');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_ERROR', 'en', 'Errors');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE', 'it', 'Risorsa');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE', 'en', 'Resource');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_DESCRIPTION', 'it', 'Descrizione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_DESCRIPTION', 'en', 'Description');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_DETAILS', 'it', 'Vai al dettaglio');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_DETAILS', 'en', 'Go to details');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_OFF', 'it', 'Non Attivo');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_OFF', 'en', 'Not Active');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_FREE', 'it', 'Attivo, Accesso Libero');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_FREE', 'en', 'Active, Free Access');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_AUTH', 'it', 'Attivo, Utenti Registrati');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_AUTH', 'en', 'Active, Registered Users');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_LOCK', 'it', 'Metodo Attivo, Utenti Registrati con Autorizzazione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_LOCK', 'en', 'Active, Registered Users with Permission');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_NA', 'it', 'Metodo Non Disponibile');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_STATUS_NA', 'en', 'Method Not Available');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_NO_RESOURCES', 'it', 'Non ci sono Risorse API disponibili.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_NO_RESOURCES', 'en', 'No API Resources available at the moment.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_TABLE_SUMMARY', 'it', 'La tabella elenaca le Risorse API disponibile nel sistema. Nome della risorsa, la sua descrizione e lo stato di ciascun metodo.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_TABLE_SUMMARY', 'en', 'The table lists the API Resources available in the system. Method name, description, group and the status of each method.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAME', 'it', 'Nome');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAME', 'en', 'Name');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAMESPACE', 'it', 'Namespace');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_NAMESPACE', 'en', 'Namespace');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_SOURCE', 'it', 'Sorgente');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_SOURCE', 'en', 'Source');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_URI', 'it', 'URI');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_RESOURCE_URI', 'en', 'URI');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION', 'it', 'Estensione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION', 'en', 'Extension');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION_NOTE', 'it', '''.xml'' per la risposta in formato xml e ''.json'' per la risposta in formato json.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_EXTENSION_NOTE', 'en', '''.xml'' for response in xml format and ''.json'' for json.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_KO', 'it', 'Non disponibile');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_KO', 'en', 'Not available');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD', 'it', 'Metodo');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD', 'en', 'Method');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_OK', 'it', 'Disponibile');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_OK', 'en', 'Available');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTHORIZATION', 'it', 'Autorizzazione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTHORIZATION', 'en', 'Authorization');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_FREE', 'it', 'Nessuna, questo metodo è pubblico');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_FREE', 'en', 'None, this method is public');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_WITH_PERM', 'it', 'Utenti registrati con permesso');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_WITH_PERM', 'en', 'Registered users with permission');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_SIMPLE', 'it', 'Utenti registrati');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_AUTH_SIMPLE', 'en', 'Registered users');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMAS', 'it', 'Schema XML');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMAS', 'en', 'XML Schemas');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_REQ', 'it', 'Richiesta');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_REQ', 'en', 'Request');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_RESP', 'it', 'Risposta');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_SCHEMA_RESP', 'en', 'Response');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_PARAMS_SUMM', 'it', 'Questa tabella mostra i parametri per la richiesta del metodo. Per ciascuno di essi ci sono tre colonne: il nome del parametro, la descrizione del parametro e l''indicazione di obbligatorietà.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_PARAMS_SUMM', 'en', 'This table shows the request parameters for this method. For each of them there are three columns: the parameter name, the parameter description and whether if it''s mandatory or not.');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_REQUEST_PARAMS', 'it', 'Parametri');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_METHOD_REQUEST_PARAMS', 'en', 'Parameters');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_NAME', 'it', 'Nome');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_NAME', 'en', 'Name');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_DESCRIPTION', 'it', 'Descrizione');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_DESCRIPTION', 'en', 'Description');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_REQUIRED', 'it', 'Obbligatorio');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_PARAM_REQUIRED', 'en', 'Mandatory');
        DELETE FROM localstrings where keycode = 'YES';
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('YES', 'it', 'Si');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('YES', 'en', 'Yes');
        DELETE FROM localstrings where keycode = 'NO';
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('NO', 'it', 'No');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('NO', 'en', 'No');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_LIST', 'it', 'Lista delle Risorse API');
        INSERT INTO localstrings(keycode, langcode, stringvalue) VALUES ('ENTANDO_API_GOTO_LIST', 'en', 'API Resource List');
    ```


    **MySQL - \*Serv** database

    ```sql
        CREATE TABLE `api_oauth_consumers` (
          `consumerkey` varchar(100) NOT NULL,
          `consumersecret` varchar(100) NOT NULL,
          `description` varchar(500) NOT NULL,
          `callbackurl` varchar(500),
          `expirationdate` date DEFAULT NULL,
          PRIMARY KEY (`consumerkey`)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

        CREATE TABLE `api_oauth_tokens` (
          `accesstoken` varchar(100) NOT NULL,
          `tokensecret` varchar(100) NOT NULL,
          `consumerkey` varchar(500) NOT NULL,
          `lastaccess` date DEFAULT NULL,
          `username` varchar(40) NOT NULL,
          PRIMARY KEY (`accesstoken`)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

        ALTER TABLE apicatalog_status CHANGE method resource VARCHAR(100);
        ALTER TABLE apicatalog_status ADD COLUMN httpmethod VARCHAR(6);
        UPDATE apicatalog_status SET httpmethod = 'GET';
        ALTER TABLE apicatalog_status CHANGE httpmethod httpmethod VARCHAR(6) NOT NULL;
        ALTER TABLE apicatalog_status ADD COLUMN isactive_temp TINYINT(4);
        UPDATE apicatalog_status SET isactive_temp = isactive;
        ALTER TABLE apicatalog_status DROP COLUMN isactive;
        ALTER TABLE apicatalog_status CHANGE isactive_temp isactive TINYINT(4);
        ALTER TABLE apicatalog_status DROP PRIMARY KEY;
        ALTER TABLE apicatalog_status
          ADD CONSTRAINT apicatalog_status_pkey PRIMARY KEY(resource, httpmethod);
        ALTER TABLE apicatalog_status ADD COLUMN authenticationrequired TINYINT(4);
        ALTER TABLE apicatalog_status ADD COLUMN authorizationrequired VARCHAR(100);
        ALTER TABLE apicatalog_status RENAME TO apicatalog_methods;
        ALTER TABLE apicatalog_services CHANGE parentapi resource VARCHAR(100) DEFAULT NULL;

    ```

