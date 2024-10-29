### Step-by-Step Improvement of Query Average Speed 
<img width="492" alt="스크린샷 2024-10-29 11 46 32" src="https://github.com/user-attachments/assets/ee7d43fb-9996-4cab-bf24-2bd96a25e587">



**Final Improvement: 26s -> 16s**

# Queries Executed in the Search API

When a search API request is made, the following four query methods are executed:

- **TemplateJpaRepository.findAll()**
  - Fetches "templates" along with the "categories," resulting in an N + 1 problem.
  
- **TemplateTagJpaRepository.findAllByTemplate()**
  - Fetches tags for each template individually.
  - Fetches "template tags" while querying "tags," resulting in an N + 1 problem.
  
- **ThumbnailJpaRepository.fetchByTemplate()**
  - Fetches thumbnails for each template individually.
  - Fetches "thumbnails" while querying "source codes," resulting in an N + 1 problem.
  
- **MemberJpaRepository.fetchByTemplateId()**
  - Fetches the author member of the template.
  - Contains unnecessary logic.

The total number of templates is N, the total number of categories is C, the average number of tags per template is T, and the average number of source codes per template is SC. The following number of queries will be executed:

-> O(N * (C + T + SC))

# 1. Improving the N + 1 Problem

## Improving Category Retrieval for N + 1 Problem

### Before Improvement
- Each of the M "templates" fetches the "category" once.

<img width="707" alt="image" src="https://github.com/user-attachments/assets/7318ba34-9a63-4b92-bc4a-9540d45b6863">

## Improving Tag Retrieval for N + 1 Problem
`TemplateTagJpaRepository.findAllByTemplate()` -> TemplateTag(1) + Tag(N)

### Before Improvement
- Each of the M "templates" fetches "template tags" once.
- For the N "template tags" fetched, queries the "tags."

<img width="488" alt="image" src="https://github.com/user-attachments/assets/fad94525-fb59-4383-ac7a-ca24713515eb">

### After Applying Fetch Join

```java
@Query("""
        SELECT tt, t
        FROM TemplateTag tt
        JOIN FETCH tt.tag t
        WHERE tt.id.templateId = :templateId
        """)
List<TemplateTag> findAllByTemplate(Template template);
```

<img width="505" alt="image" src="https://github.com/user-attachments/assets/86e9f6c4-2ca5-4f3c-949a-fe95bbc13566">

---

## Improving Thumbnail Retrieval

### Before Improvement

<img width="648" alt="image" src="https://github.com/user-attachments/assets/14672b88-e12e-4121-94b2-20ff29f9d2d7">

### After Applying Fetch Join

```java
@Query("""
        SELECT t, sc
        FROM Thumbnail t
        JOIN FETCH t.sourceCode sc
        WHERE t.template = :template
        """)
```

<img width="517" alt="image" src="https://github.com/user-attachments/assets/9024263a-9622-4d92-836e-051c631b9ca6">

# 2. Improving Logic

- Fetch the Template's TemplateTags into a List.
- Fetch the Template's Thumbnails into a List.

### Before Improvement

<img width="600" src="https://github.com/user-attachments/assets/3b8e12aa-95b2-4a40-a187-b3ce6e8a55fa">

### After Improvement

<img width="600" src="https://github.com/user-attachments/assets/be092eab-7e47-417a-86f9-097d830cf754">

# 3. Creating Full-Text Search Index

```SQL
ALTER TABLE template ADD FULLTEXT INDEX idx_template_fulltext (title, description);
ALTER TABLE source_code ADD FULLTEXT INDEX idx_source_code_fulltext (content, filename);
```
