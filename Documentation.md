## Changes made
Documented changes to files relating to CoDel.


### dn_aqm_codel.h

```c
struct codel_status {
	uint16_t	dropping; 
	aqm_time_t	drop_next_time; 
	aqm_time_t	first_above_time; 
	//uint16_t	isqrt;
	uint16_t	inv;
	uint16_t	maxpkt_size; 
};
```
The original CoDel algorithm depended on the inverse square root of the variable count, while the modified version depends on the inverse of count.



### dn_aqm_codel.c

In dn_aqm_codel.h, the structure dn_aqm_code_parms is defined as <br/>

```c
struct dn_aqm_codel_parms { 
	aqm_time_t	target; 
	aqm_time_t	interval; 
	uint32_t	flags; 
};
```
<br><br>

The original parameters 
```c
codel_sysctl = {5000 * AQM_TIME_1US, 100000 * AQM_TIME_1US, 0};
```
were modified to
```c
codel_sysctl = {5000 * AQM_TIME_1US, 30000 * AQM_TIME_1US, 0};
```
This was done to change the interval of 100ms In CoDel to 30ms in the modified version.
<br><br>
The control law was also changed from the inverse square root law, to the inverse law.
```c
 aqm_time_t 
 control_law(struct codel_status *cst, struct dn_aqm_codel_parms *cprms,
 	aqm_time_t t)
 {
 	uint32_t count;
	uint64_t temp;
	count = cst->count;
	if (count == 1) {
		//cst->isqrt = (1UL<< FIX_POINT_BITS) * 7/10;
		cst->inv = (1UL<< FIX_POINT_BITS) * 5/10;
		return t + cprms->interval;
	}
	//temp = (uint32_t) cst->isqrt * cst->isqrt;
	temp = (uint32_t) cst->inv;
	//temp = (3ULL<< (FIX_POINT_BITS*2)) - (count * temp);
	temp = (2ULL<< (FIX_POINT_BITS*2)) - (count * temp);
	//temp >>= (1 + 8); 
	temp >>= (8);
	//temp = (cst->isqrt * temp) >> (FIX_POINT_BITS + FIX_POINT_BITS - 8);
	//cst->isqrt = temp;
	temp = (cst->inv * temp) >> (FIX_POINT_BITS + FIX_POINT_BITS - 8);
	cst->inv = temp;
	return t + ((cprms->interval * temp) >> FIX_POINT_BITS);
```

Newton's approximation method was used to calculate the inverse, as division is an expensive operation.