# 1688.item_search_img
item_search_img

Function Description (English)

test url：https://o0b.cn/iieidi

Email：huawei199512@gmail.com

获取商品的唯一标识符（商品ID）

Get the unique identifier of the product (Item ID)

返回商品基础信息：标题、类目、品牌、型号等

Return basic product information: title, category, brand, model, etc.

提供详细的价格体系：零售价、批发价、阶梯价格等

Provide detailed pricing system: retail price, wholesale price, tiered pricing, etc.

返回实时库存状态与SKU规格（颜色、尺寸等）

Return real-time stock status and SKU specifications (color, size, etc.)

获取商品主图、详情图、视频等多媒体资源链接

Get links to multimedia resources such as main images, detail images, and videos

展示供应商详细信息：公司名、联系方式、信用等级

Display supplier details: company name, contact information, credit rating

支持多语言返回结果（如中文、英文）

Support multilingual return results (e.g., Chinese, English) 2. 关键字搜索API (Keyword Search API) 功能描述 (中文)

Function Description (English)

根据输入的关键词进行商品搜索

Search for products based on input keywords

支持按分类ID筛选搜索结果

Filter search results by category ID

按价格范围进行筛选（设置最低价和最高价）

Filter by price range (set minimum and maximum price)

按销量、信用、价格等维度对结果排序

Sort results by sales volume, credit, price, etc.

分页返回搜索结果，可设置每页数量

Return search results with pagination; the number of items per page can be set

支持按发货地、起订量等B2B属性过滤

Support filtering by B2B attributes like shipping location, MOQ (Minimum Order Quantity)

返回商品列表，包含标题、图片、价格、销量等关键信息

Return a product list containing key information like title, image, price, sales volume 3. 图片搜索API (Image Search API) 功能描述 (中文)

Function Description (English)

通过上传图片或提供图片URL搜索相同或相似商品

Search for identical or similar products by uploading an image or providing an image URL

基于图片内容进行视觉相似度匹配

Perform visual similarity matching based on image content

返回搜索结果的相似度分数或匹配列表

Return a similarity score or a list of matches for the search results

在搜索结果中高亮显示图片匹配的关键特征

Highlight key features of the image match in the search results

返回匹配商品的详细信息（标题、价格、链接等）

Return detailed information of matched products (title, price, link, etc.)


{
		"items": {
		  "page": 1,
		  "pagecount": 1,
		  "page_size": 50,
		  "total_results": 670,
		  "real_total_results": 670,
		  "_ddf": "dcsop",
		  "item": [
			{
			  "title": "斗牛2.0篮球袜长筒男实战精英袜子夏季美式训练毛巾底运动长袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN011WICwh2HWQ3KnHjiz_!!2216544769158-0-cib.jpg",
			  "promotion_price": "4.50",
			  "price": "4.50",
			  "sales": 25452,
			  "num_iid": 741422477524,
			  "turn_head": "17%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/741422477524.html"
			},
			{
			  "title": "uzispro斗牛实战专业篮球袜男中筒透气长袜白色运动袜毛巾底长筒",
			  "pic_url": "https://cbu01.alicdn.com/O1CN018ebJux1VEvKr6Gp9n_!!2214892302622-0-cib.jpg",
			  "promotion_price": "4.50",
			  "price": "4.50",
			  "sales": 42816,
			  "num_iid": 722088346044,
			  "turn_head": "10%",
			  "one_psale": false,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/722088346044.html"
			},
			{
			  "title": "Sports House运动之家男士中筒轻薄透气速干骑行袜毛巾底运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01gryt0Z1EaagIxmIKS_!!2213220760368-0-cib.jpg",
			  "promotion_price": "8.80",
			  "price": "8.80",
			  "sales": 7064,
			  "num_iid": 770140338685,
			  "turn_head": "4%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/770140338685.html"
			},
			{
			  "title": "篮球袜斗牛2.0加厚毛巾底男高帮运动袜实战专业长筒精英运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01E6UDGc2I4lduJKowl_!!2213019179233-0-cib.jpg",
			  "promotion_price": "8.50",
			  "price": "8.50",
			  "sales": 258,
			  "num_iid": 671891754329,
			  "turn_head": "100%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/671891754329.html"
			},
			{
			  "title": "uzi斗牛篮球袜男长筒毛巾底运动实战专业高帮精英运动袜跑步袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01a7xmeE2ALhb1irm1Z_!!2217640348187-0-cib.jpg",
			  "promotion_price": "3.40",
			  "price": "3.40",
			  "sales": 2963,
			  "num_iid": 780676407833,
			  "turn_head": "10%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/780676407833.html"
			},
			{
			  "title": "专业运动健身篮球袜毛巾底加厚中筒袜秋春秋款透气网眼吸汗防滑男",
			  "pic_url": "https://cbu01.alicdn.com/O1CN016aE3DS2HtmHnIy3Es_!!962809209-0-cib.jpg",
			  "promotion_price": "9.99",
			  "price": "9.99",
			  "sales": 0,
			  "num_iid": 761987528022,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/761987528022.html"
			},
			{
			  "title": "冬季加厚毛巾底实战篮球袜长筒袜男款儿童吸汗运动袜子男运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01YUFURx22X8McLGYRt_!!2214236227129-0-cib.jpg",
			  "promotion_price": "5.60",
			  "price": "5.60",
			  "sales": 15132,
			  "num_iid": 688532451602,
			  "turn_head": "6%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/688532451602.html"
			},
			{
			  "title": "名郡运动袜男加厚毛巾底加固吸汗透气中筒袜防滑成人精英篮球袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01CKnxJu1Bs2hUf6VS4_!!0-0-cib.jpg",
			  "promotion_price": "9.10",
			  "price": "9.10",
			  "sales": 710,
			  "num_iid": 653148381717,
			  "turn_head": "4%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/653148381717.html"
			},
			{
			  "title": "精英透气减震中筒篮球袜实践专业防滑运动袜成人篮球袜男厂家现货",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01sG5R9h1aPypIH5eQS_!!2211654813323-0-cib.jpg",
			  "promotion_price": "9.50",
			  "price": "9.50",
			  "sales": 0,
			  "num_iid": 653286057986,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/653286057986.html"
			},
			{
			  "title": "斗牛实战篮球袜男中筒袜子毛巾底美式专业精英袜高帮跑步运动长袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01Ur2CIo1a1FUH9aKLO_!!2206579883269-0-cib.jpg",
			  "promotion_price": "7.00",
			  "price": "7.00",
			  "sales": 10639,
			  "num_iid": 669891228529,
			  "turn_head": "4%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/669891228529.html"
			},
			{
			  "title": "篮球袜子男士秋冬款高筒青少年户外运动马拉松男款跑步加大码长筒",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01dfXX8x1RrA3Edsr1o_!!2217071622164-0-cib.jpg",
			  "promotion_price": "7.90",
			  "price": "7.90",
			  "sales": 142,
			  "num_iid": 806170126460,
			  "turn_head": "18%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/806170126460.html"
			},
			{
			  "title": "精英中筒号码篮球袜加厚毛巾底专业实战吸汗透气儿童高帮运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01NCARbG22X8O8TR6S1_!!2214236227129-0-cib.jpg",
			  "promotion_price": "5.50",
			  "price": "5.50",
			  "sales": 6802,
			  "num_iid": 720954480636,
			  "turn_head": "14%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/720954480636.html"
			},
			{
			  "title": "秋冬精英篮球袜成人库里中筒训练休闲运动袜儿童实战袜子男批发",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01nQUvB12C84km4crcU_!!3325968428-0-cib.jpg",
			  "promotion_price": "5.20",
			  "price": "5.20",
			  "sales": 332,
			  "num_iid": 798116072673,
			  "turn_head": "20%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/798116072673.html"
			},
			{
			  "title": "Sports  House运动之家中筒篮球袜男士实战精英袜专业透气运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01v04wHY1EaaW1CLK4u_!!2213220760368-0-cib.jpg",
			  "promotion_price": "27.90",
			  "price": "27.90",
			  "sales": 5,
			  "num_iid": 677610557211,
			  "turn_head": "100%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/677610557211.html"
			},
			{
			  "title": "秋冬款斗牛男长筒加厚透气袜子训练篮球袜高筒黑白加厚跑步运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01PveiGZ26QxfBpASwX_!!2216099147657-0-cib.jpg",
			  "promotion_price": "4.00",
			  "price": "4.00",
			  "sales": 7518,
			  "num_iid": 831422893241,
			  "turn_head": "5%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/831422893241.html"
			},
			{
			  "title": "马拉松专业跑步袜子男款中筒加厚底毛巾专业运动登山长跑专用篮球",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01dZu7IQ1RrA12q4ErK_!!2217071622164-0-cib.jpg",
			  "promotion_price": "6.90",
			  "price": "6.90",
			  "sales": 1449,
			  "num_iid": 770945741637,
			  "turn_head": "6%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/770945741637.html"
			},
			{
			  "title": "斗牛2.0篮球袜加厚毛巾底男高帮运动实战专业长中筒精英运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01yMt8m32I4lcS8R4tf_!!2213019179233-0-cib.jpg",
			  "promotion_price": "8.00",
			  "price": "8.00",
			  "sales": 0,
			  "num_iid": 669809148670,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/669809148670.html"
			},
			{
			  "title": "篮球袜斗牛2.0加厚毛巾底 男高帮运动实战专业长中筒精英跑步袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01E6UDGc2I4lduJKowl_!!2213019179233-0-cib.jpg",
			  "promotion_price": "7.50",
			  "price": "7.50",
			  "sales": 133,
			  "num_iid": 669928804591,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/669928804591.html"
			},
			{
			  "title": "男士专业运动袜加厚毛巾底中筒袜精英篮球袜子批发马拉松跑步袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN015A7e9F2BECgxPe9pj_!!2594558306-0-cib.jpg",
			  "promotion_price": "9.50",
			  "price": "9.50",
			  "sales": 990,
			  "num_iid": 811789062063,
			  "turn_head": "14%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/811789062063.html"
			},
			{
			  "title": "篮球袜ins潮球鞋百搭实战夏季男女款中长筒户外运动袜登山跑步袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01KmoWMb2I4leRZ4pFB_!!2213019179233-0-cib.jpg",
			  "promotion_price": "8.30",
			  "price": "8.30",
			  "sales": 0,
			  "num_iid": 683833547297,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/683833547297.html"
			},
			{
			  "title": "新款篮球袜斗牛升级2.0 男袜中长筒毛巾底高筒跑步运动健身袜批发",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01pcgPeh1u2tP9jZQfi_!!2216951685980-0-cib.jpg",
			  "promotion_price": "5.00",
			  "price": "5.00",
			  "sales": 976,
			  "num_iid": 771674463355,
			  "turn_head": "11%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/771674463355.html"
			},
			{
			  "title": "斗牛2.0实战篮球袜子男女夏季毛巾底运动精英中筒高帮长筒美式",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01URre6q1eJLmsAwW8k_!!2217499383850-0-cib.jpg",
			  "promotion_price": "3.90",
			  "price": "3.90",
			  "sales": 3824,
			  "num_iid": 773006759707,
			  "turn_head": "60%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/773006759707.html"
			},
			{
			  "title": "斗牛2.0篮球袜长筒男防滑精英袜子夏季美式吸汗毛巾底运动长袜潮",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01bjJffD2FbL57CrZmq_!!2216690118898-0-cib.jpg",
			  "promotion_price": "4.40",
			  "price": "4.40",
			  "sales": 26093,
			  "num_iid": 745926553203,
			  "turn_head": "17%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/745926553203.html"
			},
			{
			  "title": "杰琳妮篮球袜专业运动袜子棉质吸汗男中帮筒防滑加厚毛巾底精英袜",
			  "pic_url": "https://cbu01.alicdn.com/img/ibank/10838525476_999154398.jpg",
			  "promotion_price": "9.00",
			  "price": "9.00",
			  "sales": 0,
			  "num_iid": 591594713555,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/591594713555.html"
			},
			{
			  "title": "跨境批发高筒毛巾底运动袜成人防滑耐磨精英袜加厚减震专业篮球袜",
			  "pic_url": "https://cbu01.alicdn.com/img/ibank/14883545048_2081160537.jpg",
			  "promotion_price": "7.00",
			  "price": "7.00",
			  "sales": 6,
			  "num_iid": 616610129381,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/616610129381.html"
			},
			{
			  "title": "全明星篮球袜 库里中筒毛巾底防滑缓震篮球袜子男女实战运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01dLmsiV2I4leXNPYdJ_!!2213019179233-0-cib.jpg",
			  "promotion_price": "8.50",
			  "price": "8.50",
			  "sales": 0,
			  "num_iid": 682672337264,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/682672337264.html"
			},
			{
			  "title": "实战篮球袜男款吸汗防滑压力袜透气毛巾底跑步袜篮球运动袜可定制",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01LO5dP128PFHgl605P_!!3301127924-0-cib.jpg",
			  "promotion_price": "3.80",
			  "price": "3.80",
			  "sales": 4532,
			  "num_iid": 734741070341,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/734741070341.html"
			},
			{
			  "title": "uzispro斗牛实战专业篮球袜男中筒透气长袜白色运动袜毛巾底长筒",
			  "pic_url": "https://cbu01.alicdn.com/O1CN018ebJux1VEvKr6Gp9n_!!2214892302622-0-cib.jpg",
			  "promotion_price": "4.50",
			  "price": "4.50",
			  "sales": 4128,
			  "num_iid": 742657187828,
			  "turn_head": "25%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/742657187828.html"
			},
			{
			  "title": "秋冬专业骑行袜男士实战运动袜棉吸汗毛巾底袜子中长筒篮球袜批发",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01rphMEO2C84mkhpus3_!!3325968428-0-cib.jpg",
			  "promotion_price": "9.50",
			  "price": "9.50",
			  "sales": 833,
			  "num_iid": 704424717851,
			  "turn_head": "7%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/704424717851.html"
			},
			{
			  "title": "篮球袜男款专业毛巾底吸汗透气中筒防滑运动袜子训练比赛精英袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01Z8CDKL1UeHlVwAdxJ_!!2217559972542-0-cib.jpg",
			  "promotion_price": "8.50",
			  "price": "8.50",
			  "sales": 6,
			  "num_iid": 807176678488,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/807176678488.html"
			},
			{
			  "title": "篮球袜子专业斗牛2.0运动袜防滑减震加厚毛巾底速干透气实战训练",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01UtkIQO2DdyEYgyqA4_!!2218705568633-0-cib.jpg",
			  "promotion_price": "3.80",
			  "price": "3.80",
			  "sales": 6752,
			  "num_iid": 842460944328,
			  "turn_head": "13%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/842460944328.html"
			},
			{
			  "title": "UZISACE斗牛2.0实战篮球袜长筒高帮批发运动袜精英毛巾底",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01jmTmYz2HkcJ3FLDVh_!!2215717369189-0-cib.jpg",
			  "promotion_price": "4.40",
			  "price": "4.40",
			  "sales": 11357,
			  "num_iid": 745245196802,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/745245196802.html"
			},
			{
			  "title": "篮球袜男运动袜实战美式中高筒精英毛巾底袜子儿童青少年高筒袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01p932L11RiuyFyq9m5_!!2218670462146-0-cib.jpg",
			  "promotion_price": "3.80",
			  "price": "3.80",
			  "sales": 181,
			  "num_iid": 857283158531,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/857283158531.html"
			},
			{
			  "title": "男士斗牛篮球袜 加厚毛巾底精英袜 男女长筒高帮任意起毛运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01sgdu5K1zT3zRS3WLH_!!2212841996714-0-cib.jpg",
			  "promotion_price": "8.50",
			  "price": "8.50",
			  "sales": 135,
			  "num_iid": 696070175282,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/696070175282.html"
			},
			{
			  "title": "斗牛篮球袜2.0加厚毛巾底男高帮运动袜实战专业长筒精英运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01E6UDGc2I4lduJKowl_!!2213019179233-0-cib.jpg",
			  "promotion_price": "7.50",
			  "price": "7.50",
			  "sales": 3,
			  "num_iid": 679157061155,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": true,
			  "detail_url": "https://detail.1688.com/offer/679157061155.html"
			},
			{
			  "title": "7A抗菌防臭篮球袜任意毛圈袜佛山袜子厂家压力运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01eaObku2EHofnB7AlQ_!!2218126628720-0-cib.jpg",
			  "promotion_price": "18.00",
			  "price": "18.00",
			  "sales": 18,
			  "num_iid": 823692281758,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/823692281758.html"
			},
			{
			  "title": "斗牛实战毛巾底篮球袜子男女夏季运动精英中筒高帮长筒美式专业",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01imbOLD1GB3sGYuZf4_!!2217856810583-0-cib.jpg",
			  "promotion_price": "4.50",
			  "price": "4.50",
			  "sales": 1190,
			  "num_iid": 810313701974,
			  "turn_head": "13%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/810313701974.html"
			},
			{
			  "title": "学生中筒实战篮球袜男斗牛加厚毛巾底跑步袜成人训练精英运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01BfI4oh1ddDNkZglf4_!!2218019753758-0-cib.jpg",
			  "promotion_price": "8.00",
			  "price": "8.00",
			  "sales": 193,
			  "num_iid": 809885172242,
			  "turn_head": "8%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/809885172242.html"
			},
			{
			  "title": "球员版赞助款专业篮球袜 圣诞袜子全明星实战毛巾底中高帮运动袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01wXoDCq1Gt1a7mC6Zv_!!1696660679-0-cib.jpg",
			  "promotion_price": "8.60",
			  "price": "8.60",
			  "sales": 20,
			  "num_iid": 636001273784,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/636001273784.html"
			},
			{
			  "title": "篮球袜男女成人毛巾底休闲跑步比赛竞技专业实战训练防滑运动袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01zYzN081X5ss1etE3Y_!!2218255762873-0-cib.jpg",
			  "promotion_price": "5.90",
			  "price": "5.90",
			  "sales": 0,
			  "num_iid": 816472914490,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/816472914490.html"
			},
			{
			  "title": "实战专业篮球袜子毛巾底高筒运动精英男中筒跑步长筒训练美式刺绣",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01XkybzX1boXzDGTYz8_!!2887673512-0-cib.jpg",
			  "promotion_price": "6.80",
			  "price": "6.80",
			  "sales": 2007,
			  "num_iid": 847021791094,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/847021791094.html"
			},
			{
			  "title": "篮球袜子男中长筒毛巾袜吸汗加厚高腰精英袜羽毛球户外运动袜批发",
			  "pic_url": "https://cbu01.alicdn.com/img/ibank/9185631127_1613437381.jpg",
			  "promotion_price": "8.50",
			  "price": "8.50",
			  "sales": 13,
			  "num_iid": 575016254552,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/575016254552.html"
			},
			{
			  "title": "批发可印刷logo训练运动袜耐磨吸汗透气高筒袜专业实战精英篮球袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01LtMhmD22VIk7FJpWZ_!!2207283727125-0-cib.jpg",
			  "promotion_price": "5.00",
			  "price": "5.00",
			  "sales": 6,
			  "num_iid": 616605085357,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/616605085357.html"
			},
			{
			  "title": "icewhite篮球袜中筒袜毛巾底凯尔特人勇士湖人雷霆火箭猛实战袜",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01kLTqiZ2HtJcpBVcv8_!!2201523679208-0-cib.jpg",
			  "promotion_price": "15.00",
			  "price": "15.00",
			  "sales": 0,
			  "num_iid": 597463170587,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/597463170587.html"
			},
			{
			  "title": "螺纹篮球袜精英袜厚底袜tuban运动袜男袜春夏吸汗中筒男士",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01OejNjo1jFkeloUJYi_!!2207434519-0-cib.jpg",
			  "promotion_price": "9.75",
			  "price": "9.75",
			  "sales": 0,
			  "num_iid": 714975903243,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/714975903243.html"
			},
			{
			  "title": "篮球袜夏季男士中筒袜吸汗透气运动袜毛巾底实战精英篮球袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01PeQ7we28PFBVamj6e_!!3301127924-0-cib.jpg",
			  "promotion_price": "8.20",
			  "price": "8.20",
			  "sales": 266,
			  "num_iid": 675219005870,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/675219005870.html"
			},
			{
			  "title": "专业篮球袜 实战运动袜毛巾底防滑加厚袜透气 中筒袜子",
			  "pic_url": "https://cbu01.alicdn.com/O1CN01rvoTgd1GTpxeuz44g_!!3015030624-0-cib.jpg",
			  "promotion_price": "8.00",
			  "price": "8.00",
			  "sales": 2,
			  "num_iid": 704816412193,
			  "turn_head": "0%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/704816412193.html"
			},
			{
			  "title": "斗牛篮球袜实战专业精英中筒篮球袜加厚毛巾底吸汗透气运动袜批发",
			  "pic_url": "https://cbu01.alicdn.com/O1CN018OUUM125B6JQAPL7o_!!3334657487-0-cib.jpg",
			  "promotion_price": "3.80",
			  "price": "3.80",
			  "sales": 289,
			  "num_iid": 810931806071,
			  "turn_head": "12%",
			  "one_psale": false,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/810931806071.html"
			},
			{
			  "title": "可授权品牌 四季男士精英篮球袜高筒运动袜男毛巾底加厚吸汗防滑",
			  "pic_url": "https://cbu01.alicdn.com/img/ibank/3904484278_540331614.jpg",
			  "promotion_price": "3.69",
			  "price": "3.69",
			  "sales": 27,
			  "num_iid": 545979569884,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/545979569884.html"
			},
			{
			  "title": "男女精英篮球袜 防滑透气吸汗运动袜加厚毛巾底中筒袜子 厂家直供",
			  "pic_url": "https://cbu01.alicdn.com/img/ibank/13736781644_284035295.jpg",
			  "promotion_price": "11.50",
			  "price": "11.50",
			  "sales": 0,
			  "num_iid": 614184195004,
			  "turn_head": "0%",
			  "one_psale": true,
			  "is_jxhy": false,
			  "detail_url": "https://detail.1688.com/offer/614184195004.html"
			}
		  ]
		},
		"error_code": "0000",
		"reason": "ok",
		"secache": "805dd061d51a733c7a85711ba0a36267",
