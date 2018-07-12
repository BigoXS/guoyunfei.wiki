Welcome to the guoyunfei wiki!
#uv定位的方式
#####第一步：取当天通过ip解析出来的城市
###第二步：如果ip解析不出来城市或者解析出来的城市是其他，则取用户最后一次下单地址
###第三步：如果用户没有下过单，则取用户最后一次定位到的访问城市

select 
a.user_id,
case 
when b.city is not null and b.city <> 'other' then b.city
else c.vc_city
end as vc_city
from bi_work.user_vip_card_need a 
LEFT JOIN bi_work.da_log_visit_city b on a.dt=b.dt and a.user_id=b.user_id
LEFT JOIN dw.dm_user_info_phones c on a.user_id=c.vc_user_id
where a.dt='2018-06-27'

####订单大区定位
CASE
when a.vc_warehouse like '%MRYXTJ%' OR a.vc_warehouse like '%MRYXBJN%' then '华北'
when a.vc_warehouse like '%MRYXNJ%' OR a.vc_warehouse like '%MRYXSH%' then '华东'
when a.vc_warehouse like '%MRYXSZ%' then '华南'
else '其他'
end


CASE
when l_region_aid in (23,102) then '北京'
when a.vc_warehouse like '%MRYXTJ%' OR a.vc_warehouse like '%MRYXBJN%' then '京外'
when a.vc_warehouse like '%MRYXNJ%' OR a.vc_warehouse like '%MRYXSH%' then '华东'
when a.vc_warehouse like '%MRYXSZ%' then '华南'
else '其他'
end


######
select * 
from bi_work.shj_city_region 


####首页uv
select * 
from bi_work.da_log_visit_city a 
where `index` is not null and `index`<>'0'
limit 100;

######会员开卡
select a.*,
b.vip_name
from bi_work.user_vip_card_need a 
LEFT JOIN bi_work.vip_card b on a.card_internal_id=b.id
where dt='2018-06-27'
limit 10;
type=1:主动开卡，买卡，花钱开卡
type=0：赠送，不花钱


#####有效会员
select * 
from dw.hy_user_type
where vc_date='2018-06-28'
limit 1000;
不是一整天都是会员用户
l_vip_type=1：会员用户
l_vip_type=2:储值用户
会员优先级更高





######券领取
			select distinct user_id from dw_mryx.as_cp_user_vouchers0  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers1  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers10 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers11 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers12 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers13 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers14 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers15 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers16 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers17 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers18 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers19 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers2  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers20 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers21 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers22 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers23 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers24 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers25 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers26 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers27 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers28 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers29 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers3  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers30 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers31 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers32 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers33 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers34 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers35 where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers4  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers5  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers6  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers7  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers8  where created_at>='2018-06-28' and created_at<'2018-06-28 02:00:00'   and voucher_internal_id='yy-fxdspq-hdmgclz-180628'  and used=0 union
			select distinct user_id from dw_mryx.as_cp_user_vouchers9  where  created_at>='2018-06-28'and created_at<'2018-06-28 02:00:00'  and voucher_internal_id='yy-fxdspq-hdmgclz-180628'   and used=0
;


###http://dc.missfresh.cn/#/views/_273/sheet1?:iid=1
###http://dc.missfresh.cn/#/views/_392/sheet0?:iid=2



####订单表

select 
a.vc_order_no,
a.vc_weixin_user_id,
a.dt_pay_time,
ifnull(a.nu_payment,0) '支付金额',
ifnull(a.nu_post_fee,0) '邮费',
ifnull(a.nu_vip_price,0) '会员价',
ifnull(a.nu_cost,0) '商品成本',
ifnull(a.nu_refund_payment,0) '退款',
IFNULL(a.nu_balance_discount*a.nu_balance_payment,0) '返现金额',
ifnull(b.nu_disc_spu_fee,0) '商品促销费',
case when vc_shop_code in ('club_baidu','eleme_missfresh')
   then  ifnull(nu_payment,0) -ifnull(nu_flat_express_fee,0)+ifnull(nu_flat_subsidy,0)-ifnull(nu_flat_fee,0)
    else ifnull(nu_payment,0)-ifnull(a.nu_refund_payment,0)-ifnull(a.nu_balance_payment,0)*ifnull(nu_balance_discount,0)
 end '实收收入',
case when vc_shop_code in ('club_baidu','eleme_missfresh')
   then  ifnull(nu_payment,0) -ifnull(nu_flat_express_fee,0)+ifnull(nu_flat_subsidy,0)-ifnull(nu_flat_fee,0)-ifnull(nu_cost,0)
    else  ifnull(nu_payment,0)-ifnull(a.nu_refund_payment,0)-ifnull(a.nu_balance_payment,0)*ifnull(nu_balance_discount,0)-ifnull(nu_cost,0) 
end '实收毛利',
case when vc_shop_code in ('club_baidu','eleme_missfresh')
then ifnull(nu_vip_price,0) +IFNULL(nu_post_fee,0)-(ifnull(a.nu_payment,0) -ifnull(a.nu_flat_express_fee,0)+ifnull(a.nu_flat_subsidy,0)-ifnull(nu_flat_fee,0))-ifnull(b.nu_disc_spu_fee,0)
else 
ifnull(nu_vip_price,0) +IFNULL(nu_post_fee,0)-ifnull(nu_payment,0)+ifnull(a.nu_balance_payment,0)*ifnull(nu_balance_discount,0)-ifnull(b.nu_disc_spu_fee,0)
end '营销补贴费' yy_butie,
case 
when date(d.dt_pay_time_first_as)=yesterday then '新客'
ELSE '老客'
end  as  vc_new_old_day,
case 
when date_format(d.dt_pay_time_first_as,'%Y-%m')=date_format(dangyue_start,'%Y-%m') then '新客'
ELSE '老客'
end  as vc_new_old_month,
case 
when a.vc_shop_code in ('club_missfresh','vip_missfresh','as_missfresh','h5_missfresh','weixin_app') then  1
else 0
end shop_order,
if(cc.act_name in ('邀请礼包','邀请礼包2','邀请礼包3'),1,0) as l_invite_flag,        -- 邀请标志
if(a.vc_packet_coupon_no like 'newuser_%' or a.vc_product_coupon_no like 'newuser_%' ,1,0) as l_is_new_coupon ,-- 首单券 
a.vc_warehouse,
a.l_region_aid,
ifnull(b.nu_disc_spu_fee,0) shangpincuxiao
from dw.dm_order a 
left join dw_mryx.yy_order_spu_01_dim b on a.vc_order_no=b.vc_order_no
LEFT JOIN dw.dm_user d on a.vc_weixin_user_id=d.vc_user_id
left join dw_mryx.dim_coupon_cfg cc on a.vc_packet_coupon_no = cc.coupon_id
where l_pay_date=yesterday_new
and  a.vc_shop_code in ('club_missfresh','vip_missfresh','as_missfresh','h5_missfresh','weixin_app')
and vc_order_status <> '40'
and l_order_type <> 40 -- 排除补发订单
and vc_nation_flag <> '5'
GROUP BY a.vc_order_no



case  
when vc_new_old_month ='新客' or l_is_new_coupon =1  then yy_butie 
else 0 
end  as  nu_mm_zwlx_fee, 
case  
when  l_invite_flag=0  and  vc_new_old_month ='老客' and  l_is_new_coupon =0  then yy_butie
else 0 
end  as  nu_mm_yunying_fee ,
case   
when l_invite_flag=1  and    vc_new_old_month ='老客' and  l_is_new_coupon =0 then yy_butie
else 0
end as  nu_mm_znll_fee ;