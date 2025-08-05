# Final_project_Ecommerce
-- What is the total revenue generated over the entire period?

select round(sum(price*quantity),2) as Total_revenue
from orderdetails od
left join products p on od.productid = p.productid;


-- Revenue Excluding Returned Orders

select round(sum(price*quantity),2) as Total_revenue
from orderdetails od
join products p on od.productid = p.productid
join orders o on o.orderid = od.orderid
where o.isreturned = 0;
;



-- Total Revenue per Year / Month

select year(orderdate) as 'year',
		month(orderdate) as 'month',
		sum(price*quantity) as monthly_revenue
from orderdetails od
join products p on od.productid = p.productid
join orders o on o.orderid = od.orderid
group by orderdate 
order by orderdate;



-- Revenue by Product / Category
select productname,
		category,
        sum(price*quantity) as revenue_by_Product
from 
orderdetails od
join 
products p on od.productid = p.ProductID
group by productname,category
order by category,revenue_by_Product desc;



-- What is the average order value (AOV) across all orders?

Select avg(total_order_value)
from (select o.orderid,
		sum(price*quantity) as total_order_value
from 
orderdetails od
join 
orders o on od.orderid = o.orderid
join 
products p on od.productid = p.ProductID
group by o.orderid) as a;


-- AOV per Year / Month
select year(orderdate) as 'year',
		month(orderdate) as 'month',
        avg(Totalordervalue) as Average_order_value
from (select o.orderdate,
		sum(price*quantity) as Totalordervalue
		from orderdetails od
		join products p on od.productid = p.productid
		join orders o on o.orderid = od.orderid
		group by o.orderid) S
group by 'year', 'month'
order by 'year', 'month' ;
