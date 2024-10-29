# **Data Specification**

- Members: 10 entries  
- Categories: 100 entries (10 entries per member)  
- Tags: 2000 entries (200 entries per member)  
- Templates: 100,000 entries (10,000 entries per member)  
- Source Code: 100,000 to 500,000 entries (1 to 5 randomly generated per template)

# **Testing Conditions**

- Executed 100 times with 10 threads  
- Total of 1000 requests executed  

# **Template Modification Conditions**

- Tags used: 10  
- Source Code: 5 -> 5 (1 code for modification / 2 codes for creation / 2 codes for deletion)  
<br>

## **Before Improvement**

### Speed Measurement

Total request count: 1000  
Total elapsed time: 75215ms  
Average elapsed time: 75ms  

### Query Analysis

#### 1. Retrieve Category of Template

- **Repository**: `CategoryJpaRepository`  
- **Method**: `fetchById`  

```sql
select  
    c1_0.id,  
    c1_0.created_at,  
    c1_0.is_default,  
    c1_0.member_id,  
    m1_0.id,  
    m1_0.created_at,  
    m1_0.modified_at,  
    m1_0.name,  
    m1_0.password,  
    m1_0.salt,  
    c1_0.modified_at,  
    c1_0.name  
from  
    category c1_0  
        join  
    member m1_0  
    on m1_0.id=c1_0.member_id  
where  
    c1_0.id=?
```

- **Call Count**: 1

#### 2. Retrieve Template to be Modified

- **Repository**: `TemplateJpaRepository`  
- **Method**: `fetchById`  

```sql
select  
    t1_0.id,  
    t1_0.category_id,  
    t1_0.created_at,  
    t1_0.description,  
    (select  
         count(*)  
     from  
         likes  
     where  
         likes.template_id = t1_0.id),  
    t1_0.member_id,  
    t1_0.modified_at,  
    t1_0.title  
from  
    template t1_0  
where  
    t1_0.id=?
```

- **Call Count**: 1

#### 3. Remove Existing Connected Tags

- **Repository**: `TemplateTagRepository`  
- **Method**: `deleteAllByTemplateId`  

```sql  
select  
    tt1_0.tag_id,  
    tt1_0.template_id,  
    tt1_0.created_at,  
    tt1_0.modified_at  
from  
    template_tag tt1_0  
where  
    tt1_0.template_id=?
```
- **Call Count**: 1

```sql  
select  
    t1_0.id,  
    t1_0.created_at,  
    t1_0.modified_at,  
    t1_0.name  
from  
    tag t1_0  
where  
    t1_0.id=?
```
- **Call Count**: (Number of tags stored in the template)

#### 4. Retrieve Names of Stored Tags from Usable Tags

- **Repository**: `TagJpaRepository`  
- **Method**: `findNameByNamesIn`  

```sql    
select  
    t1_0.name  
from  
    tag t1_0  
where  
    t1_0.name in (?, ?, ?, ?, ?)
```
- **Call Count**: 1

#### 5. Retrieve Existing Tags

- **Repository**: `TagRepository`  
- **Method**: `fetchByName`  

```sql
select  
    t1_0.id,  
    t1_0.created_at,  
    t1_0.modified_at,  
    t1_0.name  
from  
    tag t1_0  
where  
    t1_0.name=?  
```

- **Call Count**: (Number of existing tags among all tags)

#### 6. Update Template Content

- Domain update query is sent late

```sql    
update  
    template  
set  
    category_id=?,  
    description=?,  
    member_id=?,  
    modified_at=?,  
    title=?  
where  
    id=?
```
- **Call Count**: 1

#### 7. (3. Tag Removal) Deletion Query Sent Late

```sql      
delete  
from  
    template_tag  
where  
    tag_id=?  
  and template_id=?
```
- **Call Count**: (Number of tags stored in the template)

#### 8. Store Existing Tags in Template

```sql        
select  
    tt1_0.tag_id,  
    tt1_0.template_id,  
    tt1_0.created_at,  
    tt1_0.modified_at,  
    t1_0.id,  
    t1_0.created_at,  
    t1_0.modified_at,  
    t1_0.name,  
    t2_0.id,  
    t2_0.category_id,  
    t2_0.created_at,  
    t2_0.description,  
    (select  
         count(*)  
     from  
         likes  
     where  
         likes.template_id = t2_0.id),  
    t2_0.member_id,  
    t2_0.modified_at,  
    t2_0.title  
from  
    template_tag tt1_0  
        join  
    tag t1_0  
    on t1_0.id=tt1_0.tag_id  
        join  
    template t2_0  
    on t2_0.id=tt1_0.template_id  
where  
    (  
     tt1_0.tag_id, tt1_0.template_id  
        ) in ((?, ?))
```
- **Call Count**: (Number of tags stored in the template)

#### 9. Retrieve Thumbnail

```sql        
select  
    t1_0.id,  
    t1_0.created_at,  
    t1_0.modified_at,  
    t1_0.source_code_id,  
    t1_0.template_id  
from  
    thumbnail t1_0  
where  
    t1_0.template_id=?
```

```sql
select  
    sc1_0.id,  
    sc1_0.content,  
    sc1_0.created_at,  
    sc1_0.filename,  
    sc1_0.modified_at,  
    sc1_0.ordinal,  
    sc1_0.template_id  
from  
    source_code sc1_0  
where  
    sc1_0.id=?
```
- **Call Count**: 1

 
#### 10. Retrieve Source Code to be Modified

```sql     
select  
    sc1_0.id,  
    sc1_0.content,  
    sc1_0.created_at,  
    sc1_0.filename,  
    sc1_0.modified_at,  
    sc1_0.ordinal,  
    sc1_0.template_id  
from  
    source_code sc1_0  
where  
    sc1_0.id=?
```

- **Call Count**: 1

#### 11. Store Tags in Template

```sql          
insert  
into  
    template_tag  
(created_at, modified_at, tag_id, template_id)  
values  
    (?, ?, ?, ?)
```

- **Call Count**: (Number of tags used)


#### 12. Store Source Code

```sql  
insert   
into  
    source_code  
(content, created_at, filename, modified_at, ordinal, template_id)  
values  
    (?, ?, ?, ?, ?, ?)
```

- **Call Count**: (Number of new source codes)


#### 13. Delete Source Code
```sql     
select  
    sc1_0.id,  
    sc1_0.content,  
    sc1_0.created_at,  
    sc1_0.filename,  
    sc1_0.modified_at,  
    sc1_0.ordinal,  
    sc1_0.template_id  
from  
    source_code sc1_0  
where  
    sc1_0.id=?
```

- **Call Count**: (Number of source codes to be deleted)

#### 14. Update Source Code
```sql     
update  
    source_code  
set  
    content=?,  
    filename=?,  
    modified_at=?,  
    ordinal=?,  
    template_id=?  
where  
    id=?
```

- **Call Count**: (Number of source codes to be updated)

#### 15. Delete Source Code (Query sent later)

```sql     
delete  
from  
    source_code  
where  
    id=?
```

- **Call Count**: (Number of source codes to be deleted)

#### 16. Count Source Codes

```sql     
select  
    count(sc1_0.id)  
from  
    source_code sc1_0  
where  
    sc1_0.template_id=?
```

- **Call Count**: 1

<br>

## **Actions Needed for Improvement**

<br>

### Index Improvement
#### Tag Table 

- Index Proposal: 
	- `name` 
		- **Reason**: Tags used in templates are queried by their names.
		- Additional Requirement: Yes, `CREATE INDEX idx_tag_name ON tag(name);`

### Query Optimization

#### Improving `Template

JpaRepository`

1. **Fetching Tags of a Template**: Fetch tags of a template on the template's fetch method.

   - **Call Count Reduction**: 1 (increased query complexity)
  
2. **Optimizing Get Method**: Return existing tag IDs with names when fetching names for existing tags in the usable tags retrieval.

   - **Call Count Reduction**: `number of tags to be added in the template` + `number of tags already existing`

3. **Template ID**: When calling `fetchById`, also fetch category information along with member IDs.

4. **Reduce Redundant Queries**: Execute batch delete operations for tags and source codes rather than executing them individually.

5. **Implementation**: Implement caching for tags to reduce repetitive DB queries.

#### Store Existing Tags in Templates

1. After fetching tags by name, utilize a collection to avoid redundant calls.
2. Create batch inserts for the template_tag entity.
3. Optimize the fetch of tags within the `store` method.

### Aggregation and Batch Operations

1. **Batch Inserts for Source Codes**: When saving multiple source codes, do batch inserts to minimize the number of calls made to the database.
  
2. **Utilizing Transactional Operations**: Ensure that the operations are done within a transaction to maintain atomicity.

### Overall Recommendations

- As a long-term strategy, consider implementing a caching layer (like Redis) for templates, tags, and source codes to significantly reduce database queries and improve performance. 

- For frequent queries, establish a read replica for the database to offload read operations.