## Entity
The following entities are located in the **Entity** package
1. AdEntity
2. AvatarEntity
3. CommentEntity
4. ImageEntity
5. UserEntity

All entities are marked with the **@Entity** annotation to reflect them in tabular form in the database.

The @Data annotation allows you not to prescribe methods in classes: getters and setters, equals and hashCode, toString. This annotation is used thanks to the following framework:
```maven
   <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>1.18.26</version>
            <scope>provided</scope>
        </dependency>