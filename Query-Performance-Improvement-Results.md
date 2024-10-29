# Data Specifications

- **Members**: 10 entries  
- **Categories**: 100 entries (10 per member)  
- **Tags**: 2000 entries (200 per member)  
- **Templates**: 100,000 entries (10,000 per member)  
- **Source Codes**: 100,000 to 500,000 entries (1 to 5 randomly generated per template)  

# Test Conditions

- Executed 100 times with 10 threads  
- Total of 1000 requests executed  

# Templates

## Template Creation

> Related Wiki: [[Query Performance Improvement - Template Creation]]

### Before Improvement

- Total request count: 1000  
- Total elapsed time: 81569 ms  
- Average elapsed time: 81 ms  

### After Improvement

- Total request count: 1000  
- Total elapsed time: 50798 ms  
- Average elapsed time: 50 ms    

<br>

## Single Template Retrieval

> Related Wiki: [[Query Performance Improvement - Single Template Retrieval]]

### Before Improvement 

- Total request count: 1000  
- Total elapsed time: 51851 ms  
- Average elapsed time: 51 ms   

### After Improvement

- Total request count: 1000  
- Total elapsed time: 40136 ms  
- Average elapsed time: 40 ms   

<br>

## Template Update

> Related Wiki: [[Query Performance Improvement - Template Update]]

### Before Improvement

- Total request count: 1000  
- Total elapsed time: 75215 ms  
- Average elapsed time: 75 ms   

### After Improvement

- Total request count: 1000  
- Total elapsed time: 60483 ms  
- Average elapsed time: 60 ms     

<br>

## Template Search

> Related Wiki: [[Query Performance Improvement - Template Search]]

### Before Improvement

- 26 seconds  

### After Improvement

- 16 seconds  

![image](https://github.com/user-attachments/assets/bfaac97f-4345-4082-b96d-e25be4f0edfc)

<br>

## Template Deletion

> Related Wiki: [[Query Performance Improvement - Template Deletion]]

### Before Improvement 

- Total request count: 1000  
- Total elapsed time: 89103 ms  
- Average elapsed time: 89 ms   

### After Improvement

- Total request count: 1000  
- Total elapsed time: 51689 ms  
- Average elapsed time: 51 ms   

---

# Tags

## Tag Retrieval

> Related Wiki: [[Query Performance Improvement - Tag Retrieval]]

### Before Improvement 

- Total request count: 1000  
- Total elapsed time: 5268308 ms  
- Average elapsed time: 5268 ms   

### After Improvement

- Total request count: 1000  
- Total elapsed time: 92743 ms  
- Average elapsed time: 92 ms    

<br>

---

# Members 

## Member Information Retrieval

> No improvements made  
> Related Wiki: [[Query Performance Improvement - Member Information Retrieval]]

### Performance

- Total request count: 1000  
- Total elapsed time: 13072 ms  
- Average elapsed time: 13 ms   

<br>

## Member Name Duplication Check

> No improvements made  
> Related Wiki: [[Query Performance Improvement - Member Name Duplication Check]] 

### Performance

- Total request count: 1000  
- Total elapsed time: 12656 ms  
- Average elapsed time: 12 ms   

<br>

---

# Categories 

## Category List Retrieval

> Related Wiki: [[Query Performance Improvement - Category List Retrieval]] 

### Before Improvement 

- Total request count: 1000  
- Total elapsed time: 26638 ms  
- Average elapsed time: 26 ms   

### After Improvement

- Total request count: 1000  
- Total elapsed time: 22197 ms  
- Average elapsed time: 22 ms   
