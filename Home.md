Welcome to the Graded-Lab-4-DBMS wiki!


3)	Display the total number of customers based on gender who have placed orders of worth at least Rs.3000.


select count(cus_name) as 'Total Customers', cus_gender from (
	select * from (
		select C.CUS_NAME, C.CUS_GENDER, O.* from customer c
		inner join 
		`order` o
		on c.CUS_ID = o.cus_id
		where o.ord_amount >= 3000
	) as CO
	group by CO.cus_id
) as CO2
group by cus_gender


4)	Display all the orders along with product name ordered by a customer having Customer_Id=2


select p.pro_name as 'ProductName', o.* from `order` o
inner join supplier_pricing sp
on o.PRICING_ID = sp.PRICING_ID
inner join product p
on p.PRO_ID = sp.pro_id
where o.CUS_ID = 2;


5)	Display the Supplier details who can supply more than one product


select * from supplier where SUPP_ID IN (
select supp_id from supplier_pricing group by SUPP_ID
having count(SUPP_ID) > 1
)


6)	Find the least expensive product from each category and print the table with category id, name, product name and price of the product


select C.CAT_ID, C.CAT_NAME, 
Min(SP_P.MinPrice) as 'MinPrice'
 from Category C inner join (
	select P.*, SP.MinPrice from product P inner join (
		select pro_id, min(SUPP_PRICE) as MinPrice from supplier_pricing 
		group by pro_id
	) as SP
	on P.pro_id = SP.PRO_ID
) as SP_P
on C.CAT_ID = SP_P.CAT_ID
group by SP_P.CAT_ID


7)	Display the Id and Name of the Product ordered after “2021-10-05”.

select p.PRO_ID, p.PRO_NAME, o.ORD_DATE from product p
inner join supplier_pricing sp
ON p.PRO_ID = sp.pro_ID
inner join `order` o
on sp.PRICING_ID = o.PRICING_ID
where o.ORD_DATE > "2021-10-05"; 



8)	Display customer name and gender whose names start or end with character 'A'.

select cus_name, cus_gender from customer where cus_name like 'A%'
OR cus_name like '%A';

9)	Create a stored procedure to display supplier id, name, rating and Type_of_Service. For Type_of_Service, If rating =5, print “Excellent Service”,If rating >4 print “Good Service”, If rating >2 print “Average Service” else print “Poor Service”.

select S.SUPP_NAME, SP_RO_2.*,

CASE
	WHEN AverageRating = 5 THEN 'Excellent Service'
	WHEN AverageRating > 4 THEN 'Good Service'    
	WHEN AverageRating > 2 THEN 'Average Service'    
    ELSE 'Poor Service'
END As 'TypeOfService'
  from supplier S inner join (
select SUPP_ID, AVG(RAT_RATSTARS) as AverageRating from (
	select SP.SUPP_ID, RO.ORD_ID, RO.RAT_RATSTARS 
	from supplier_pricing SP inner join (
		select O.ORD_ID, O.PRICING_ID, R.RAT_RATSTARS from 
		`Order` O inner join Rating R ON
		O.ORD_ID = R.ORD_ID
	) as RO
	on SP.PRICING_ID = RO.PRICING_ID
) as SP_RO
group by supp_id
) as SP_RO_2
ON S.SUPP_ID = SP_RO_2.SUPP_ID;


======================

Procedure Creation - 'DisplaySupplierDetails'

==============================

call DisplaySupplierDetails();
