# **Welcome to the FulfillmentService_Ezen wiki!**

## Model(DAO, DTO) Class Name & Package Name

- 패키지(util) : DBManager (DBCP) - 패키지(admin) : AdminDAO, AdminDTO
- 패키지(customer) : CustomerDAO, CustomerDTO - 패키지(storage) : StorageDAO, StorageDTO
- 패키지(invoice) : InvoiceDAO, InvoiceDTO - 패키지(purchasing) : PurchasingDAO, PurchasingDTO
- 패키지(transport) : TransportDAO, TransportDTO - 패키지(charge) : ChargeDAO, ChargeDTO
- 패키지(pay) : PayDAO, PayDTO - 패키지(order) : OrderDAO, OrderDTO
- 패키지(release) : ReleaseDAO, ReleaseDTO

## Controller Class Name & Package Name

- productProc.java(상품목록 리스트 의류, 식품, 가전제품, 스포츠, 가구)
> 매핑 - 서블릿 : (/control/productServlet) 
- loginRegisterProc.java (고객용 로그인, 로그아웃, 회원가입 / 관리자용 로그인 로그아웃)
> 매핑 - 서블릿 : (/control/loginRegisterServlet) 
- adminStorageProc.java (청구지급조회, 판매내역조회, 매출이익조회, 발주내역 조회, 운송내역조회, 대금청구, 대금지급, 발주, 출고)
> 매핑 - 서블릿 : (/control/storageServlet) 
- adminShoppingProc.java(송장보내기, 송장내역조회, 청구)
> 매핑 - 서블릿 : (/control/shoppingServlet) 
- adminPurchasingProc.java(대금지급리스트, 발주내역조회, 상품출고)
> 매핑 - 서블릿 : (/control/purchasingServlet) 
- adminTransportProc.java(대금지급리스트, 운송내역조회)
> 매핑 - 서블릿 : (/control/transportServlet) 