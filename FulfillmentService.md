# **Welcome to the FulfillmentService_Ezen wiki!**

## Model

- 패키지(util) : DBManager (DBCP) 
- 패키지(admin) : AdminDAO, AdminDTO
- 패키지(customer) : CustomerDAO, CustomerDTO 
- 패키지(storage) : StorageDAO, StorageDTO
- 패키지(invoice) : InvoiceDAO, InvoiceDTO 
- 패키지(supplier) : SupplierDAO, SupplierDTO
- 패키지(transport) : TransportDAO, TransportDTO 
- 패키지(charge) : ChargeDAO, ChargeDTO
- 패키지(pay) : PayDAO, PayDTO 
- 패키지(order) : OrderDAO, OrderDTO
- 패키지(release) : ReleaseDAO, ReleaseDTO 
- 패키지(charge) : ChargeDAO, ChargeDTO
- 패키지(bank) : BankDAO, BankDTO

## Controller Mapping

- ProductProc.java(상품목록 리스트 의류, 식품, 가전제품, 스포츠, 가구)
> 매핑 - 서블릿 : (/control/productServlet) 
- LoginRegisterProc.java (고객용 로그인, 로그아웃, 회원가입 / 관리자용 로그인 로그아웃)
> 매핑 - 서블릿 : (/control/loginRegisterServlet) 
- OrderProc.java(발주 및 발주조회) 
> 매핑 - 서블릿 : (/control/orderServlet)
- ReleaseProc.java(출고 및 운송내역 조회)
> 매핑 - 서블릿 : (/control/releaseServlet)
- ChargeProc.java(청구 및 청구조회)
> 매핑 - 서블릿 : (/control/chargeServlet)
- PayProc.java(지급-구매처, 운송회사)
> 매핑 - 서블릿 : (/control/payServlet)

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
  - public ArrayList<StorageDTO> getAllProducts() {}
  - public StorageDTO getOneProductList(int pId) {}
  - public StorageDTO getOneProductByName(String pName) {}
  - public void updateStorage(int pQuantity, int pId) {}
  - public ArrayList<StorageDTO> getTitleProducts(int category, int page) {}
  - public int getCount() {}
  - public ArrayList<StorageDTO> getSearchProduct(String word) {}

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
  - public void updateChargeState(String gState, int gInvoiceId) {}
  - public int getCount() {}
  - public ArrayList<ChargeDTO> selectJoinAll(int page, int gAdminId) {}

## ChargeDTO

- Variable
  - private int gId;
  - private int gAdminId;
  - private int gInvoiceId;
  - private String gBankId;
  - private String gProductName;
  - private int gQuantity;
  - private int gPrice;
  - private String gDate;
  - private String gState;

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
  - public ArrayList<OrderDTO> getAllOrderLists(int oAdminId) {}
  - public OrderDTO getOneOrderList(int oAdminId, int oProductId) {}
  - public int getCount() {}
  - public ArrayList<OrderDTO> selectJoinAll(int page, int oAdminId) {}
  - public void updateOrderState(String oState, int oId) {}

## OrderDTO
  - private int oId;
  - private int oAdminId;
  - private int oProductId;
  - private int oQuantity;
  - private int oPrice;
  - private int oTotalPrice;
  - private String oDate;
  - private String oState;

---
# package : invoice

## InvoiceDAO

- Method
  - public void addInvoice(InvoiceDTO vDto) {}
  - public ArrayList<InvoiceDTO> getAllInvoiceLists() {}
  - public InvoiceDTO getOneInvoice(String vId) {}
  - public void updateInvoiceState(String vState, int vId) {}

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
  - private String vState;

---
# package : release

## ReleaseDAO

- Method
  - public ArrayList<ReleaseDTO> getAllReleaseLists() {}
  - public void addReleaseList(ReleaseDTO rDto) {}
  - public ReleaseDTO getOneReleaseList(String rTransportId) {}
  - public void updateReleaseState(ReleaseDTO rDto) {}
  - public int getCount() {}
  - public ArrayList<ReleaseDTO> selectJoinAll(int page, int rTransportId) {}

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
  - public void updateBank(BankDTO bDto, int bBalance, String operator) {}
  - public BankDTO getOneBankList(int bAdminId) {}

## BankDTO
  - private String bId;
  - private int bAdminId;
  - private int bBalance;

---
# package : pay

## PayDAO

- Method
  - public ArrayList<PayDTO> getTransportList() {}
  - public int listCount(int rTransportId) {}
  - public ArrayList<PayDTO> searchTransprotList(int searchId) {}
  - public void addPayList(PayDTO yDto) {}
  - public PayDTO getBank(int rTransportId) {}
  - public void updateBank(int totalPrice,int rTransportId) {}
  - public ArrayList<PayDTO> getAllPayLists() {}
  - public int getCount() {}

## PayDTO
  - private int yId;
  - private String yBankId;
  - private int yAdminId;
  - private int yPrice;
  - private String yDate;
  - private String yState;
  - private int rTransportId;
  - private String rDate;
  - private String bId;
  - private int bBalance;