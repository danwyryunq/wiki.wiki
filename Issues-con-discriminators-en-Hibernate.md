Cuando se tiene que definir un <discriminator> en el mapping xml que tiene una clase con herencias, el tag discriminator debe ponerse al inicio del class, antes de definir las columnas: 

Mal: 
    <hibernate-mapping default-access="field">
        <class name="domain.Notification" table="Notifications">
            <id column="ID" name="id">
                <generator class="native" />
            </id>
            <property name="timestamp" type = "org.joda.time.contrib.hibernate.PersistentDateTime"/>
            <discriminator column="type" type="domain.NotificationType"/>
        </class>
    </hibernate-mapping>

__BIEN:__
    <hibernate-mapping default-access="field">
        <class name="domain.Notification" table="Notifications">
            <id column="ID" name="id">
                <generator class="native" />
            </id>
            <property name="timestamp" type = "org.joda.time.contrib.hibernate.PersistentDateTime"/>
            <discriminator column="type" type="domain.NotificationType"/>
        </class>
    </hibernate-mapping>
