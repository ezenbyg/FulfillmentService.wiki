# **Welcome to the FulfillmentService_Ezen wiki!**

## Model(DAO, DTO) Class Name & Package Name

- 패키지(util) : DBManager (DBCP) - 패키지(admin) : AdminDAO, AdminDTO
- 패키지(customer) : CustomerDAO, CustomerDTO - 패키지(storage) : StorageDAO, StorageDTO
- 패키지(invoice) : InvoiceDAO, InvoiceDTO - 패키지(supplier) : SupplierDAO, SupplierDTO
- 패키지(transport) : TransportDAO, TransportDTO - 패키지(charge) : ChargeDAO, ChargeDTO
- 패키지(pay) : PayDAO, PayDTO - 패키지(order) : OrderDAO, OrderDTO
- 패키지(release) : ReleaseDAO, ReleaseDTO - 패키지(charge) : ChargeDAO, ChargeDTO
- 패키지(bank) : BankDAO, BankDTO

## Controller Class Name & Package Name

- ProductProc.java(상품목록 리스트 의류, 식품, 가전제품, 스포츠, 가구)
> 매핑 - 서블릿 : (/control/productServlet) 
- LoginRegisterProc.java (고객용 로그인, 로그아웃, 회원가입 / 관리자용 로그인 로그아웃)
> 매핑 - 서블릿 : (/control/loginRegisterServlet) 
- StorageProc.java (청구지급조회, 판매내역조회, 매출이익조회, 발주내역 조회, 운송내역조회, 대금청구, 대금지급, 발주, 출고)
> 매핑 - 서블릿 : (/control/storageServlet) 
- ShoppingProc.java(송장보내기, 송장내역조회, 청구)
> 매핑 - 서블릿 : (/control/shoppingServlet) 
- SupplierProc.java(대금지급리스트, 발주내역조회, 상품출고)
> 매핑 - 서블릿 : (/control/supplierServlet) 
- TransportProc.java(대금지급리스트, 운송내역조회)
> 매핑 - 서블릿 : (/control/transportServlet) 
- ChargeProc.java(각 관리자의 청구/지급 및 조회)
> 매핑 - 서블릿 : (/control/chargeServlet) 

---
# package : admin 

## AdminDAO

- Method 
  - public ArrayList<AdminDTO> getAllAdmins() {}
  - public int verifyIdPassword(String id, String password) {}
  - public String getLastId() {}
  - public AdminDTO getOneAdmin(String aUserId) {}

## AdminDTO 

- Variable 
  - private int aId;
  - private String aUserId;
  - private String aName;
  - private String aPassword;

---
# package : customer

## CustomerDAO

- Method
  - public int verifyIdPassword(String cUserId, String password) {}
  - public ArrayList<CustomerDTO> getAllCustomers() {}
  - public void addCustomer(CustomerDTO cDto) {}
  - public String getLastId() {}
  - public CustomerDTO getOneCustomer(String cUserId) {}

## CustomerDTO 

- Variable 
  - private int cId;
  - private String cUserId;
  - private String cName;
  - private String cPassword;

---
# package : storage 

## StorageDAO 

- Method
  - public ArrayList<StorageDTO> getProducts(int category) {}

## StorageDTO

- Variable 
  - private int pId;
  - private String pName;
  - private String pImgName;
  - private int pPrice;
  - private int pQuantity;
  - private int pAdminId;

---
# package : charge

## ChargeDAO

- Method
  - public ArrayList<ChargeDTO> getAllChargeLists() {}
  - public void addChargeList(ChargeDTO gDto) {}
  - public ChargeDTO getOneChargeList(String gInvoiceId) {}

## ChargeDTO

- Variable
  - private int gId;
  - private int gAdminId;
  - private int gInvoiceId;
  - private String gProductName;
  - private int gQuantity;
  - private int gPrice;
  - private String gDate;
---
# package : pay

## PayDAO

## PayDTO

   - private int yId;
   - private int yBankId;
   - private int yAdminId;
   - private int yPrice;
   - private String yDate;
   - private String yState;
---

# package : control

## LoginRegisterProc

- Action 
  - customersLogin
  - adminsLogin
  - logout
  - register
---
# package : order

## OrderDAO

- Method
  - public void orderProducts(OrderDTO oDto) {}
  - public ArrayList<OrderDTO> getAllOrderLists() {}

## OrderDTO
  - private int oId;
  - private int oAdminId;
  - private int oProductId;
  - private int oQuantity;
  - private int oPrice;
  - private int oTotalPrice;
  - private String oDate;

---
# package : invoice

## InvoiceDAO

- Method
  - public void addInvoice(InvoiceDTO vDto) {}
  - public ArrayList<InvoiceDTO> getAllInvoiceLists() {}
  - public InvoiceDTO getOneInvoice(String vId) {}

## InvoiceDTO
  - private int vId;
  - private String vName;
  - private String vTel;
  - private String vAddress;
  - private int vProductId;
  - private String vProductName;
  - private int vQuantity;
  - private String vDate;
  - private int vAdminId;

---
# package : release

## ReleaseDAO

- Method
  - public ArrayList<ReleaseDTO> getAllReleaseLists() {}
  - public void addReleaseList(ReleaseDTO rDto) {}
  - public ReleaseDTO getOneReleaseList(String rTransportId) {}
  - public void updateReleaseState(ReleaseDTO rDto) {}

## ReleaseDTO
  - private int rId;
  - private int rTransportId;
  - private int rShoppingId;
  - private int rInvoiceId;
  - private String rName;
  - private String rTel;
  - private String rAddress;
  - private String rProductName;
  - private int rQuantity;
  - private String rDate;
  - private int rPrice;
  - private String rState;

---
# package : bank

## BankDAO

- Method
  - public ArrayList<BankDTO> getAllBankLists() {}
  - public void updateBank(BankDTO bDto, int balance) {}

## BankDTO
  - private String bId;
  - private int bAdminId;
  - private int bBalance;

---
# package : pay

## PayDAO

- Method
  - public void addPayList(PayDTO yDto) {}
  - public ArrayList<PayDTO> getAllPayLists() {}
  - public void updatePayState(PayDTO yDto) {}

## PayDTO
  - private int yId;
  - private int yBankId;
  - private int yAdminId;
  - private int yPrice;
  - private String yDate;
  - private String yState;