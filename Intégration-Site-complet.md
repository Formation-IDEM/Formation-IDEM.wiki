Création d'un nouveau thème, intégration d'un site complet magento.
Utilisez local.xml pour structurer les thèmes.
Local.xml surcharge tous les autres layout de magento. Cela permet de structurer rapidement un thème.
info : http://blog.belvg.com/use-a-local-xml-file.html
![HomePage](http://bloggento.fr/maket/Idem/1-home-integration.png)
Découpe : http://bloggento.fr/maket/Idem/

Code pour ajouter une classe sur les liens header :+1: <reference name="top.links">
                <!-- add My Account -->
                <!-- default position 10 -->
                <action method="addLink" translate="label title" module="customer">
                    <label>My Account</label>
                    <url helper="customer/getAccountUrl"/>
                    <title>My Account</title>
                    <prepare/>
                    <urlParams/>
                    <position>10</position>
                    <liParams>
                        <class>top-account</class>
                    </liParams>
                    <aParams>
                        <class>top-account-a</class>
                    </aParams>
                    <beforeText/>
                    <afterText/>
                </action>