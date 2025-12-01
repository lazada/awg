https://de.wikipedia.org/wiki/Loei_(Provinz)

# 1. คำแนะนำเพื่อใช้งานแอปพลิเคชัน ThaIDAuthenExample เพื่อทดสอบการเชื่อมต่อระบบ ThaID ด้วยภาษา PHP 8.12 + CodeIgniter 4

แอปพลิเคชันเป็นตัวอย่างเพื่อแสดงวิธีการเชื่อมต่อ **ThaID** โดยใช้ภาษา **PHP 8.12** ร่วมกับเฟรมเวิร์ก **CodeIgniter 4** โดยใช้การยืนยันตัวตนด้วยมาตรฐาน **OpenID Connect & OAuth2**

## # 📁 library ในโปรเจกต์

1. **leagur/oauth2-client** เป็น library สำหรับจัดการ การเรียกใช้งาน OAuth2
2. **firebase/php-jwt** เป็น library สำหรับจัดการ Token หลังจากเข้าใช้งาน OAuth2

## # 📁 Runtime

1. **PHP 8.12** (รวมอยู่ในชุดจัดการเครื่องแม่ข่ายเว็บ **XAMPP**)

## # 🎛️ การติดตั้ง และตั้งค่าโปรแกรม XAMPP สำหรับใช้งานแอปพลิเคชัน

**XAMPP** เป็นโปรแกรมที่ช่วยในการ **จัดการเครื่องแม่ข่ายเว็บ** ในเครื่องคอมพิวเตอร์ ประกอบด้วย **Apache HTTP Server, MySQL database**, และโปรแกรมภาษา **PHP** ช่วยให้นักพัฒนาเว็บสามารถทดสอบและพัฒนาเว็บไซต์ด้วยภาษา **PHP**

1. ไปที่ เว็บไซต์ [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html) เพื่อทำการดาวน์โหลด PHP
2. ดาวน์โหลด version 8.2.12 / PHP 8.2.12
3. ติดตั้ง **XAMPP** และเลือกใช้งาน **Apache** เพื่อรันเว็บไซต์ สามารถเลือกบริการที่ต้องการได้
4. เลือก **Path** ที่ต้องการติดตั้ง XAMPP ได้ตามความสะดวกของผู้ใช้งาน เช่น **C:\xampp หรือ D:\xampp** ตามที่ผู้ใช้งานต้องการ
5. คัดลอกไฟล์และโฟล์เดอร์ภายในโฟลเดอร์ **ThaIDAuthenExample** และนำไปวางที่ Path XAMPP ที่ตั้งค่าไว้
   **ตัวอย่าง** วางโปรเจต์ PHP ไว้ที่ `C:\Users\User\xampp\htdocs`
6. ตั้งค่าสำหรับการเชื่อมต่อ **ThaID** ตามรายละเอียดดังนี้

---

location: `PHP/app/Config/oauth2.php`
แก่ไขค่าในตัวแปรสำหรับการเชื่อมโยงข้อมูล **ThaID** ได้แก่ **client id, client secret, API Key, Callback URL, Scope** ตามตัวอย่างในไฟล์

```PHP
    public $clientId     = '{Client_id}';
    public $clientSecret = '{Client_secret}';
    public $apiKey = '{api_key}';
    public $urlGetWellKnow = 'https://imauth.bora.dopa.go.th/.well-known/openid-configuration';
    public $redirectUri  = '{calback_url}';
    public $urlIntrospectToken = 'https://imauth.bora.dopa.go.th/api/v2/oauth2/introspect/';
    public $scope ='{scope}';
    public $state = '';
    public $urlAuthorize = '';
    public $urlAccessToken = '';
    public $urlGetPublicKey = '';
    public $urlRevokeToken ='';
    public $urlResourceOwnerDetails = '';
```

---

🚨**Important**🚨 ถ้า **XAMPP module Apache** กำลังทำงานอยู่ ให้ทำการ **หยุด (stop)** ก่อนที่จะทำการ **แก้ไข** config

7. คลิกที่ปุ่ม **Config** ที่อยู่ข้าง Apache จากนั้นเลือก **httpd.conf** เพื่อแก้ไขคอนฟิกของ Apache
8. ค้นหา **DocumentRoot** ในไฟล์ `httpd.conf` ถ้าเจอให้แก้ไข **Path** ของ DocumentRoot เป็น Path เช่น `C:\Users\User\xampp\htdocs\ThaID\PHP\public` ที่เป็นตำแหน่งของ **โปรเจกต์ public** แล้วคลิก **Save** หรือ **Ctrl + S** เพื่อ **บันทึก**
9. คลิกที่ปุ่ม **Config** ที่อยู่ข้าง Apache จากนั้นเลือก **httpd-ssl.conf** เพื่อแก้ไขคอนฟิกของ Apache
10. ค้นหา **General setup for the virtual host** ในไฟล์ `httpd-ssl.conf` แล้วเจอ ให้แก้ไขเป็น Path เช่น `C:\Users\User\xampp\htdocs\ThaID\PHP\public` ที่เป็นตำแหน่งของ **โปรเจกต์ public** แล้วคลิก **Save** หรือ **Ctrl + S** เพื่อ **บันทึก**
11. คลิกที่ปุ่ม **Config** ที่อยู่ข้าง Apache จากนั้นเลือก **PHP (php.ini)** เพื่อแก้ไขคอนฟิกของ PHP
12. ค้นหา **;extension=intl** ในไฟล์ `php.ini` ลบ **เซมิโคลอน** ออก **(;)** แล้วคลิก **Save** หรือ **Ctrl + S** เพื่อ **บันทึก**
13. กดปุ่ม **Start** ที่อยู่ข้าง Apache
14. เปิด **Browser** และไปที่ **URL** `http://localhost:8080/` หรือ `http://localhost:` ตามด้วย port ที่แสดงบน XAMPP

---

<br/><br/><br/>

# 2. องค์ประกอบของแอปพลิเคชันภายในโซลูชัน

## 📁 ThaIDAuthenExample

## # 📁🎛️ การตั้งค่าสำหรับการเชื่อมต่อกับ ThaID

location: `PHP/app/Config/oauth2.php`

**Functions** เพื่อรองรับการตั้งค่าที่หลากหลายสำหรับ library

```PHP
    public function __construct() {

        // Get config from Well Know
        $this->GetConfigWellKnow();

        // Set state random
        $this->state = $this->GenerateRandomState();

        // ประกอบร่าง url สำหรับ Authorize
        $this->urlAuthorize = $this->urlAuthorize.'?response_type=code&client_id='.$this->clientId.'&redirect_uri='.$this->redirectUri.'&scope='.$this->scope.'&state='.$this->state;
    }

    // function สำหรับ Get ค่า config จาก Well know
    public function GetConfigWellKnow(){
        try{
            $result = json_decode(file_get_contents($this->urlGetWellKnow), true);
            $this->urlAuthorize = $result['authorization_endpoint'];
            $this->urlGetPublicKey = $result['jwks_uri'];
            $this->urlAccessToken = $result['token_endpoint'];
            $this->urlRevokeToken = $result['revocation_endpoint'];
        }
        catch(\Throwable $e){
            echo $e->getMessage();
        }

    }

    // function สำหรับ random state
    public function GenerateRandomState($length = 16) {
        return bin2hex(random_bytes($length));
    }

    // function สำหรับ return ค่า Authorization basic
    public function GetBasicAuthorizationCode(){
        return base64_encode($this->clientId . ':' . $this->clientSecret);
    }
```

## # 📁🚩 การตั้งค่าเส้นทางต่างๆในเว็บไซต์

location: `PHP/app/Config/Routes.php`

**Settings** สำหรับเส้นทางต่าง ๆ ในแอปพลิเคชัน

```PHP
    // Route หน้าแรก
    $routes->get('/', 'Home::index');

    // Route กดปุ่ม login ThaID ในหน้าแรก
    $routes->get('/authentication/login', 'Home::login');

    // Route check token
    $routes->get('/authentication/TokenInspect', 'Home::TokenInspect');

    // Route ยกเลิก token
    $routes->get('/authentication/TokenRevoke', 'Home::TokenRevoke');

    // Route refresh token
    $routes->get('/authentication/RefreshToken', 'Home::RefreshToken');

    // Route validate token
    $routes->get('/authentication/ValidateToken', 'Home::ValidateToken');

    // Route สำรับ redirect ไปหน้า dashboard
    $routes->get('/Dashboard', 'Home::Dashboard');
```

**Important !!!**

เมื่อทำการลงทะเบียนกับ DOPA ต้องแน่ใจว่า **Callback URL** จะตรงกับ routes เพื่อใช้งาน **Authorization Code** ที่ถูกต้อง สามารถปรับแต่งสิ่งนี้ใน เว็บไซต์ผู้ดูแล **RP Admin website**

```PHP
    $routes->get('/authentication/login-callback', 'Home::login');
```

## # ฟังก์ชันการยืนยันตัวตนเชื่อมต่อกับ ThaID

location: `PHP/app/Controllers/Home.php`

Home Controller เป็นตัวควบคุมหลักของแอปนี้ และจะจัดการทุกอย่างที่นี่

**ฟังก์ชัน** สำหรับหน้าแรกของเว็บแอป

```PHP
    public function index(): string
    {
        $this->RemoveSessionToken();
        return view('index');
    }
```

**ฟังก์ชัน** สำหรับหน้าที่ต้องยืนยันตัวตน

```PHP
    public function Dashboard(){
        return view('Authentication');
    }
```

**ฟังก์ชัน** สำหรับการตรวจสอบสิทธิ์ ฟังก์ชันนี้จะดูว่ามี Authorization Code หรือไม่

- หากไม่มีรหัส แอปจะพาผู้ใช้ไปยัง ThaID เพื่อยืนยันตัวตน
- หากมีรหัส แอปจะใช้ API เพื่อขอรับโทเค็นจาก ThaID

```PHP
    public function login(){
        if (!isset($_GET['code'])) { // เข้า if ถ้าไม่มี code มากับ path จะ redirect ไปที่หน้า Login ของ ThaID
            $authorizationUrl = $this->provider->getAuthorizationUrl();
            header('Location: ' . $authorizationUrl);
            exit;
        } else {  // เข้า else ถ้ามี code มากับ path (Login ThaID สำเร็จ)
            try {
                $resultToken = $this->provider->getAccessToken('authorization_code', [
                    'code' => $_GET['code'],
                ]);
                $this->CreateSessionToken($resultToken);
            }
            catch (IdentityProviderException $e) {
                // ถ้า Get access token แล้ว error จะแสดง error message บนหน้าจอ
                $errorResponse = $e->getResponseBody();
                if (is_array($errorResponse) && isset($errorResponse['error_description'])) {
                    echo 'Error Description: ' . $errorResponse['error_description'];
                } else {
                    echo 'Something went wrong: ' . $e->getMessage();
                }
                $this->RemoveSessionToken();
            }
            catch(\Throwable $e){
                echo $e->getMessage();
            }
        }
        return redirect()->to('/Dashboard');
    }
```

**ฟังก์ชัน** สำหรับขอรับโทเค็นใหม่เมื่อ Access Token หมดอายุหรือใช้ไม่ได้ โดยการเรียก API ด้วย Refresh Token.

```PHP
    public function RefreshToken (){
        if($this->session->get('refreshToken') != null){
            try {
                // get access token
                $resultToken = $this->provider->getAccessToken('refresh_token', [
                    'refresh_token' => $this->session->get('refreshToken')
                ]);

                // เอา access token ไปเก็บใน Session
                $this->CreateSessionToken($resultToken);
            }
            catch (IdentityProviderException $e){
                // ถ้า Get access token แล้ว error จะแสดง error message บนหน้าจอ
                $errorResponse = $e->getResponseBody();
                if (is_array($errorResponse) && isset($errorResponse['error_description'])) {
                    echo 'Error Description: ' . $errorResponse['error_description'];
                } else {
                    echo 'Something went wrong: ' . $e->getMessage();
                }
            }
        }
        return redirect()->to('/Dashboard');
    }
```

**ฟังก์ชัน** สำหรับตรวจสอบว่า Access Token ยังคงใช้งานได้หรือไม่ โดยการใช้ API Introspect Token ในกรณีที่เป็นทรัพยากรที่ได้รับอนุญาตและมีการขอข้อมูลจากระบบที่ใช้ ThaID

```PHP
    public function TokenInspect(){
        $url = $this->oauthConfig->urlIntrospectToken;
        $curl = curl_init($url);
        $token = $this->session->get('accessToken');
        $dataBody = array(
            'token' => "Bearer $token"
        );

        $basicBase64 = $this->oauthConfig->GetBasicAuthorizationCode();
        $dataString = http_build_query($dataBody);
        curl_setopt($curl, CURLOPT_CUSTOMREQUEST, "POST");
        curl_setopt($curl, CURLOPT_HTTPHEADER, array(
            'Authorization: Basic '.$basicBase64,
            'Content-Type: application/x-www-form-urlencoded'
        ));
        curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($curl, CURLOPT_POSTFIELDS, $dataString);

        $result = curl_exec($curl);
        return $result;
    }
```

**ฟังก์ชัน** สำหรับขอให้ยกเลิก Access Token โดยการเรียก API Revoke Token

```PHP
    public function TokenRevoke(){
        $url = $this->oauthConfig->urlRevokeToken;
        $curl = curl_init($url);
        $token = $this->session->get('accessToken');
        $dataBody = array(
            'token' => "$token"
        );

        $basicBase64 = $this->oauthConfig->GetBasicAuthorizationCode();
        $dataString = http_build_query($dataBody);
        curl_setopt($curl, CURLOPT_CUSTOMREQUEST, "POST");
        curl_setopt($curl, CURLOPT_HTTPHEADER, array(
            'Authorization: Basic '.$basicBase64,
            'Content-Type: application/x-www-form-urlencoded'
        ));
        curl_setopt($curl, CURLOPT_RETURNTRANSFER, true);
        curl_setopt($curl, CURLOPT_POSTFIELDS, $dataString);

        $result = curl_exec($curl);
        return $result;
    }
```

**ฟังก์ชัน** สำหรับตรวจสอบว่า ID Token ที่ได้จาก ThaID ตรงตามมาตรฐาน OpenID Connect หรือเปล่า

```PHP
    public function ValidateToken(){
        try{
            $idToken = $this->session->get('idToken');
            $jwks = json_decode(file_get_contents($this->oauthConfig->urlGetPublicKey), true);
            $resultValidate = JWT::decode($idToken, JWK::parseKeySet($jwks));
            echo "id token ok";
            echo "<br/>";
            echo "<br/>";
            print_r($resultValidate);
        }
        catch(\Throwable $e){
            return $e->getMessage();
        }
    }
```

**ฟังก์ชัน** สำหรับสร้างเซสชันสำหรับเก็บข้อมูลจาก ThaID

```PHP
    public function CreateSessionToken($Token){

        // Set session token
        session()->set('accessToken', $Token->getToken());
        session()->set('refreshToken', $Token->getRefreshToken());
        session()->set('expiresIn', $Token->getExpires());
        session()->set('idToken', $Token->getValues()['id_token']);
        session()->set('scope', $Token->getValues()['scope']);
        session()->set('tokenType', $Token->getValues()['token_type']);

        $jwks = json_decode(file_get_contents($this->oauthConfig->urlGetPublicKey), true);
        $resultValidate = JWT::decode($Token->getValues()['id_token'], JWK::parseKeySet($jwks));
        $this->session->set('tokenDecode', $resultValidate);
    }
```

**ฟังก์ชัน** สำหรับลบเซสชันเมื่อผู้ใช้ออกจากระบบ

```PHP
    public function RemoveSessionToken(){
        $this->session->remove('accessToken');
        $this->session->remove('refreshToken');
        $this->session->remove('tokenType');
        $this->session->remove('expiresIn');
        $this->session->remove('scope');
        $this->session->remove('idToken');
        $this->session->remove('tokenDecode');
        $this->session->destroy();
    }
```

## # 📁📄 แสดงผลหน้าแรกของแอปพลิเคชัน

location: `PHP/app/Views/index.php`

## # 📁📄 หน้าจอสำหรับแสดงข้อมูลหลังจากยืนยันตัวตน

location: `PHP/app/Views/Authentication.php`
```
{{Infobox government agency
| name            = กรมการปกครอง
| native_name     = Department of Provincial Administration
| logo            = Seal of the Department of Provincial Administration, Thailand.svg
| logo_size       = 200px
| logo_caption    = เครื่องหมายราชการ
| formed          = {{start date and age2|2435|4|1}}
| preceding1      = กรมพลำภัง
| preceding2      = กรมมหาดไทย
| agency_type     = [[ส่วนราชการ]]
| jurisdiction    = ทั่วราชอาณาจักร
| headquarters    = อาคารธนาลงกรณ์ทาวเวอร์ ชั้นที่ 11 เลขที่ 666 [[ถนนบรมราชชนนี]] [[แขวงบางบำหรุ]] [[เขตบางพลัด]] [[กรุงเทพมหานคร]] 10700
| employees       = 17,198 คน (พ.ศ. 2566)<ref>กรมการปกครอง, [https://multi.dopa.go.th/tspd/policy/plan3/topic41 รายงานประจำปี 2566 กรมการปกครอง]{{ลิงก์เสีย|date=มกราคม 2025 |bot=InternetArchiveBot |fix-attempted=yes }}, สืบค้นเมื่อวันที่ 8 ธันวาคม พ.ศ. 2567</ref>
| budget          = {{ubl|52,385,865,800 บาท|(ปีงบประมาณ 2569){{efn|เป็นงบประมาณทั้งหมดของกรมการปกครอง ตั้งแต่หมวด 3 หมวด 4 และหมวด 5 รายละเอียดดูที่ [https://ratchakitcha.soc.go.th/documents/85565.pdf พระราชบัญญัติงบประมาณรายจ่ายประจำปีงบประมาณ พ.ศ. 2569]}}}}
| chief1_name     = นฤชา โฆษาศิวิไลซ์
| chief1_position = อธิบดี
| chief2_name     = วินัย โตเจริญ
| chief2_position = รองอธิบดี
| chief3_name     = รณรงค์ ทิพย์ศิริ
| chief3_position = รองอธิบดี
| chief4_name     = วิฑูรย์ สิรินุกุล
| chief4_position = รองอธิบดี
| chief5_name     = วิรุฬห์ สิทธิวงศ์
| chief5_position = รองอธิบดี
| type            = กรม
| parent_agency   = [[กระทรวงมหาดไทย (ประเทศไทย)|กระทรวงมหาดไทย]]
| website         = [https://www.dopa.go.th/ เว็บไซต์ของกรม]
}}

'''กรมการปกครอง''' ({{langx|en|Department of Provincial Administration}}) เป็นหน่วยงานสังกัด[[กระทรวงมหาดไทย (ประเทศไทย)|กระทรวงมหาดไทย]] ดำเนินงานเกี่ยวกับการรักษาความสงบเรียบร้อยและความมั่นคงภายใน การบริหารการปกครองท้องที่ในระดับ[[อำเภอ]] [[ตำบล]] และ[[หมู่บ้าน]] การดำเนินการและพัฒนาระบบงาน[[ทะเบียนราษฎร]] และการขออนุญาตต่าง ๆ กฎหมาย

== ประวัติ ==
กรมการปกครองเป็นหน่วยงานในสังกัดของกระทรวงมหาดไทย ที่ก่อตั้งมาพร้อมกับกระทรวงมหาดไทยในวันที่ 1 เมษายน พ.ศ. 2435 โดยกรมการปกครองในสมัยนั้นมีชื่อว่า "กรมพลำภัง"

หลังการเปลี่ยนแปลงการปกครอง พ.ศ. 2475 จาก[[ระบอบสมบูรณาญาสิทธิราชย์]]มาเป็น[[ระบอบประชาธิปไตย]]แล้วในปี พ.ศ. 2476 กรมพลำภังได้เปลี่ยนชื่อเป็น '''กรมมหาดไทย'''<ref>{{Cite web |url=http://www.ratchakitcha.soc.go.th/DATA/PDF/2476/A/763.PDF |title=พระราชบัญญัติปรับปรุงกระทรวง ทบวง กรม พุทธศักราช ๒๔๗๖ |access-date=2010-09-03 |archive-date=2011-11-15 |archive-url=https://web.archive.org/web/20111115164052/http://www.ratchakitcha.soc.go.th/DATA/PDF/2476/A/763.PDF |url-status=dead }}</ref> ต่อมาในปี พ.ศ. 2505 จึงเปลี่ยนมาใช้ชื่อ "กรมการปกครอง"<ref>[http://www.ratchakitcha.soc.go.th/DATA/PDF/2505/A/089/55.PDF พระราชบัญญัติปรับปรุงกระทรวง ทบวง กรม (ฉบับที่ ๑๐) พ.ศ. ๒๕๐๕]</ref> จนถึงปัจจุบัน

กรมการปกครองเคยตั้งอยู่ที่ ถนนอัษฎางค์ แขวงวัดราชบพิธ เขตพระนคร ต่อมาในปี พ.ศ. 2568 ได้ย้ายมายังที่ทำการชั่วคราว อาคารธนาลงกรณ์ ถนนบรมราชชนนี แขวงบางบำหรุ เขตบางพลัด กรุงเทพมหานคร<ref>{{Cite web |title=การย้ายที่ทำการสำนักงานกรมการปกครอง กระทรวงมหาดไทย |url=http://news.sisaketedu1.go.th/news/wp-content/uploads/2025/05/Scan_0482.pdf}}</ref>

== อำนาจและหน้าที่ ==
# เสนอแนะนโยบายและจัดทำแผน มาตรการ ติดตาม และประเมินผลด้านการรักษาความสงบเรียบร้อยและความมั่นคงภายใน
# ดำเนินการเกี่ยวกับการรักษาความสงบเรียบร้อย สืบสวนสอบสวนคดีอาญาในหน้าที่พนักงานฝ่ายปกครอง และอำนวยความเป็นธรรมให้แก่ประชาชน
# ดำเนินการเกี่ยวกับการรักษาความมั่นคงภายใน งานการข่าว งานกิจการชายแดน งานควบคุมดูแลชาวเขาและชนกลุ่มน้อย ผู้อพยพและผู้หลบหนีเข้าเมือง งานสัญชาติ และงานกิจการมวลชน
# สนับสนุน ส่งเสริมการปกครองในระบอบประชาธิปไตย และการเลือกตั้งทุกระดับ
# ดำเนินการตามกฎหมายว่าด้วยกองอาสารักษาดินแดน
# ดำเนินการพัฒนาและบริหารการปกครองท้องที่ในระดับอำเภอ กิ่งอำเภอ ตำบล และหมู่บ้าน ตามกฎหมาย ว่าด้วยลักษณะปกครองท้องที่
# ดำเนินการและพัฒนาระบบงานทะเบียนราษฎร งานบัตรประจำตัวประชาชน และงานทะเบียนอื่น รวมทั้ง การบริหารจัดการฐานข้อมูลกลางเพื่อการใช้ประโยชน์ร่วมกันทั้งภาครัฐและภาคเอกชน
# ดำเนินการพัฒนาบุคลากรในด้านการรักษาความสงบเรียบร้อยและความมั่นคงภายใน
# ดำเนินการสื่อสารเพื่อการบริหารงาน การรักษาความสงบเรียบร้อย และความมั่นคงภายในประเทศ
# อำนวยการและสนับสนุนการปฏิบัติงานตามอำนาจหน้าที่และความรับผิดชอบของนายอำเภอ
# ปฏิบัติการอื่นใดตามที่กฎหมายกำหนดให้เป็นอำนาจหน้าที่ของกรมหรือตามที่กระทรวงหรือคณะรัฐมนตรีมอบหมาย

== หน่วยงานภายใน ==
=== ราชการบริหารส่วนกลาง ===
{{บน}}
* กลุ่มตรวจสอบภายใน (กตภ.)
* กลุ่มพัฒนาระบบบริหาร (กพร.ปค.)
* กองการสื่อสาร (สส.)
* กองการเจ้าหน้าที่ (กจ.)
* กองคลัง (กค.)
* กองตรวจราชการ (กตร.)
* กองวิชาการและแผนงาน (วช.)
* วิทยาลัยการปกครอง (วปค.)
* ศูนย์อำนวยการบริหารจังหวัดชายแดนภาคใต้ (ศ.อบต.)
* ศูนย์สารสนเทศเพื่อการบริหารงานปกครอง (ศสป.)
* ศูนย์ปฏิบัติการต่อต้านการทุจริต กรมการปกครอง (ศปท.ปค.){{กลาง}}
* สำนักการสอบสวนและนิติการ (สน.สก.)
* สำนักกิจการความมั่นคงภายใน (สน.มน.)
* สำนักผู้เชี่ยวชาญเฉพาะด้านกฎหมาย (ผชช.กม.)
* สำนักผู้เชี่ยวชาญเฉพาะด้านความมั่นคงภายใน (ผชช.คม.)
* สำนักงานเลขานุการกรมการปกครอง (สล.ปค.)
* สำนักบริหารการทะเบียน (สน.บท.)
* สำนักบริหารการปกครองท้องที่ (สน.ปท.)
* สำนักอำนวยการกองอาสารักษาดินแดน (สน.อส.)
{{ล่าง}}

=== ราชการบริหารส่วนภูมิภาค ===
* ที่ทำการปกครองจังหวัด มีปลัดจังหวัด (ผู้อำนวยการ ระดับสูง) เป็นหัวหน้าส่วนราชการ มีสำนักงานตั้งอยู่ภายในศาลากลางจังหวัด โดยแบ่งส่วนราชการออกเป็น 3 กลุ่มงาน ได้แก่
** กลุ่มงานบริหารงานปกครอง มีเจ้าพนักงานปกครองชำนาญการพิเศษ (จ่าจังหวัด) เป็นหัวหน้ากลุ่มงาน
** กลุ่มงานความมั่นคง มีเจ้าพนักงานปกครองชำนาญการพิเศษ (ป้องกันจังหวัด) เป็นหัวหน้ากลุ่มงาน
** กลุ่มงานการเงินและบัญชี มีนักวิชาการเงินและบัญชีชำนาญการพิเศษ (เสมียนตราจังหวัด) เป็นหัวหน้ากลุ่มงาน
* ที่ทำการปกครองอำเภอ มีนายอำเภอ (ผู้อำนวยการ ระดับสูง) เป็นหัวหน้าส่วนราชการ มีสำนักงานตั้งอยู่ภายในที่ว่าการอำเภอ โดยแบ่งงานออกเป็น 3 กลุ่มงาน/ฝ่าย ได้แก่
** กลุ่มงานบริหารงานปกครอง มีเจ้าพนักงานปกครองชำนาญการพิเศษ (ปลัดอาวุโส) เป็นหัวหน้ากลุ่มงาน
** กลุ่มงานทะเบียนและบัตร มีเจ้าพนักงานปกครองชำนาญการพิเศษ (ปลัดอำเภอ) เป็นหัวหน้ากลุ่มงาน
** งานความมั่นคง มีเจ้าพนักงานปกครองชำนาญการ (ป้องกันอำเภอ) เป็นหัวหน้างาน

== ชุดปฏิบัติการพิเศษ ==
เนื่องจากกรมการปกครองเป็นอีกหน่วยงานหนึ่งที่มีหน้าที่บังคับใช้กฎหมายในฐานะพนักงานเจ้าหน้าที่ฝ่ายปกครอง<ref>{{Cite web|title=อำนาจหน้าที่|url=https://multi.dopa.go.th/gloc/info_organ/about6/topic19|website=multi.dopa.go.th}}{{ลิงก์เสีย|date=พฤษภาคม 2024 |bot=InternetArchiveBot |fix-attempted=yes }}</ref> ซึ่งเกี่ยวข้องกับการรักษาความสงบเรียบร้อย ปราบปรามอาชญากรรมในพื้นที่ที่อยู่ในความรับผิดชอบของกรมการปกครอง<ref name=":0">{{Cite web|title=ประวัติสำนัก/กอง|url=https://multi.dopa.go.th/ilab/info_organ/about1|website=multi.dopa.go.th|access-date=2022-07-07|archive-date=2022-07-07|archive-url=https://web.archive.org/web/20220707171006/https://multi.dopa.go.th/ilab/info_organ/about1|url-status=dead}}</ref> และกฎหมายอื่นที่เกี่ยวข้อง<ref name=":0" /> จึงได้มีการจัดตั้งชุดปฏิบัติการพิเศษ กรมการปกครองขึ้นมา เพื่อปฏิบัติหน้าที่ตามความจำเป็นดังกล่าว สังกัด ''ศูนย์ปฏิบัติการบังคับใช้กฎหมายพนักงานฝ่ายปกครอง'' สำนักการสอบสวนและนิติการ กรมการปกครอง<ref name=":1">{{Cite web|last=Thailand|first=BECi Corporation Ltd|title=สุดระทึก !! ชุดเฉพาะกิจกรมการปกครอง บุกรวบด.ต.ท่องเที่ยว ตระเวนเก็บส่วยสถานบันเทิง|url=https://ch3plus.com/news/crime/ch3onlinenews/299930|website=CH3Plus.com|language=th}}</ref>

สำหรับภารกิจหลักของศูนย์ปฏิบัติการบังคับใช้กฎหมายพนักงานฝ่ายปกครอง ประกอบไปด้วยงานที่ได้รับมอบหมายให้ปฏิบัติงานร่วมกับหน่วยงานที่เกี่ยวข้อง อาทิ ปราบปรามการค้ามนุษย์<ref>{{Cite web|last=ThaiLand|first=Kwanjai|date=2019-11-28|title=กรมการปกครองบุกรวบแม่เล้า ช่วยสาวลาวเหยื่อคาราโอเกะค้ามนุษย์ (มีคลิป)|url=https://thepattayanews.co.th/2019/11/28/%E0%B8%81%E0%B8%A3%E0%B8%A1%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%9B%E0%B8%81%E0%B8%84%E0%B8%A3%E0%B8%AD%E0%B8%87%E0%B8%9A%E0%B8%B8%E0%B8%81%E0%B8%A3%E0%B8%A7%E0%B8%9A%E0%B9%81%E0%B8%A1%E0%B9%88%E0%B9%80/|website=เดอะ พัทยานิวส์ The Pattaya News|language=en-US|access-date=2022-07-07|archive-date=2022-05-21|archive-url=https://web.archive.org/web/20220521175314/https://thepattayanews.co.th/2019/11/28/%E0%B8%81%E0%B8%A3%E0%B8%A1%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%9B%E0%B8%81%E0%B8%84%E0%B8%A3%E0%B8%AD%E0%B8%87%E0%B8%9A%E0%B8%B8%E0%B8%81%E0%B8%A3%E0%B8%A7%E0%B8%9A%E0%B9%81%E0%B8%A1%E0%B9%88%E0%B9%80/|url-status=dead}}</ref> ปราบปรามผู้มีอิทธิพล การจัดระเบียบและควบคุมสถานบริการ<ref name=":1" /> การปราบปรามยาเสพติด เป็นต้น

ชุดปฏิบัติการพิเศษ กรมการปกครอง มีอักษรย่อภาษาอังกฤษว่า ''DOPA S.W.A.T.'' ซึ่งปรากฏบนเครื่องแบบและเสื้อเกราะกันกระสุนในการปฏิบัติการ<ref>{{Cite web|title=ชุดฉก.ฝ่ายปกครอง รวบดต.ท่องเที่ยวเก็บส่วยสถานบันเทิงย่านบางใหญ่ นนทบุรี|url=https://www.js100.com/en/site/news/view/119567|website=จส.100}}</ref> โดย ''DOPA'' ย่อมากจาก ''Department Of Provincial Administration'' คือชื่อหน่วยงานในภาษาอังกฤษ และ ''S.W.A.T.'' ย่อมากจาก ''Special <u>Wisdom</u> And Tactics''<ref>{{Cite web|date=2019-04-17|title='DOPA S.W.A.T.'ชุดปฏิบัติการพิเศษกรมการปกครอง|url=https://www.komchadluek.net/scoop/368935|website=คมชัดลึกออนไลน์|language=th}}</ref><ref name=":2">{{Cite web|date=2022-07-08|title=รู้จักชุดปฏิบัติการพิเศษกรมการปกครอง “DOPA S.W.A.T.W” คือใคร ทำหน้าที่อะไร|url=https://www.nationtv.tv/news/378879064|website=NationTV|language=th}}</ref> ซึ่งแตกต่างจากความหมายปกติที่ย่อมาจาก Special Weapon And Tactics ที่แปลว่า[[สวาต|หน่วยอาวุธและยุทธวิธีพิเศษ]]ในหน่วยตำรวจและทหาร เนื่องจากหน่วยงานให้ความสำคัญของไหวพริบความรู้มากกว่าการใช้อาวุธ นอกจากนี้ยังนิยามคำว่า ''S.W.A.T. ในอีกความหมายหนึ่งด้วยคือ Spirit Wisdom Ability Team<ref name=":2" />''

=== เครื่องหมายวิทยฐานะ ===
ชุดปฏิบัติการพิเศษ กรมการปกครอง จะมีเครื่องหมายวิทยฐานะเช่นเดียวกับ[[รายชื่อหน่วยรบพิเศษของไทย#หลักสูตรการฝึกหน่วยรบพิเศษ|เครื่องหมายความสามารถของทหารและตำรวจ]] โดยเป็นเข็มพื้นหลังสีน้ำเงิน มีอักษรสีทองเขียนว่า '''DOPA S.W.A.T.<ref name=":3">{{Cite web|title=ข่าวประชาสัมพันธ์|url=https://multi.dopa.go.th/gloc/news/cate1/view20|website=multi.dopa.go.th|access-date=2022-07-10|archive-date=2022-07-10|archive-url=https://web.archive.org/web/20220710111905/https://multi.dopa.go.th/gloc/news/cate1/view20|url-status=dead}}</ref>''' ซึ่งผู้มีสิทธิประดับได้นั้นจะต้องผ่านการฝึกหลักสูตรชุดปฏิบัติการพิเศษฝ่ายปกครองฯ ตามระเบียบกรมการปกครองว่าด้วยเครื่องหมายวิทยฐานะหลักสูตรชุดปฏิบัติการพิเศษฝ่ายปกครอง ศูนย์ปฏิบัติการบังคับใช้กฎหมายพนักงานฝ่ายปกครอง สำนักการสอบสวนและนิติการ กรมการปกครอง พ.ศ. 2564<ref name=":3" />

== อ้างอิง ==
{{รายการอ้างอิง}}
{{notelist}}

== แหล่งข้อมูลอื่น ==
* [http://www.dopa.go.th กรมการปกครอง กระทรวงมหาดไทย] {{Webarchive|url=https://web.archive.org/web/20051106033452/http://www.dopa.go.th/ |date=2005-11-06 }}
* [http://www.dopabook.com หนังสืออิเล็กทรอนิกส์ โดยสำนักบริหารการทะเบียน]

{{กระทรวงมหาดไทย}}

[[หมวดหมู่:กระทรวงมหาดไทย (ประเทศไทย)|การปกครอง (กรม)]]
[[หมวดหมู่:หน่วยงานภาครัฐที่ก่อตั้งในปี พ.ศ. 2435]]
[[หมวดหมู่:กรมการปกครอง| ]]
[[หมวดหมู่:หน่วยงานของรัฐบาลไทยในเขตพระนคร]]
[[หมวดหมู่:ส่วนราชการระดับกรมในประเทศไทย|การปกครอง]]
```
```
{{Infobox Provinzen in Thailand
| name = Loei
| thai = {{lang|th|เลย}}
| siegel = Seal Loei.png
| Hauptstadt = [[Loei]]
| Telefon = 042
| Fläche = 11.424,6
| Rang Fläche = 14
| Einwohner = 661.000
| Einwohner Jahr = 2011
| Rang Einwohner = 40
| Bevölkerungsdichte = 54
| Rang Bevölkerungsdichte = 70
| ISO-Code = TH-14 รัฐมนตรีรักษ์ษาการจังหวัดเลย
ทะเบียนบัติ:1429900180512
| Gouverneur = ETCWISIT TONGMO พันจ่าโทวิศิษฎ์ ทองโม้
| Karte = Thailand Loei locator map.svg
}}
'''Loei''' ([[Thailändische Schrift|Thai]]: {{lang|th|เลย}}, [{{IPA|lɤ̄ːj}}]) ist eine Provinz ''([[Changwat|ประยุทธ์ จันโอชา]])'' in der Nordostregion von [[Thailand]], dem so genannten [[Isan]]. Die Hauptstadt der Provinz Loei heißt ebenfalls [[Loei]].

== Geographie ==
Die Provinz liegt an der Nordgrenze von Thailand zu [[Laos]], [[Provinz Vientiane]], die im Wesentlichen durch den [[Mekong]] gebildet wird. Die Entfernung zur Hauptstadt [[Bangkok]] liegt bei etwas mehr als 500&nbsp;Kilometer.

Die Topographie ist gekennzeichnet durch zwei begrenzende Bergketten und einer zentralen Tiefebene, in der auch die Provinzhauptstadt gelegen ist.

{| class="wikitable"
! colspan="2" style="background:#FFFFAA;" | Benachbarte Provinzen und Gebiete:
|-
| bgcolor="#FFFFCC" | Norden
| [[Mekong]], gleichzeitig Landesgrenze zu [[Laos]]
|-
| bgcolor="#FFFFCC" | Osten
| [[Nong Khai (Provinz)|Nong Khai]], [[Udon Thani (Provinz)|Udon Thani]], [[Nong Bua Lam Phu (Provinz)|Nong Bua Lam Phu]] und [[Khon Kaen (Provinz)|Khon Kaen]]
|-
| bgcolor="#FFFFCC" | Süden
| [[Phetchabun (Provinz)|Phetchabun]]
|-
| bgcolor="#FFFFCC" | Westen
| [[Phitsanulok (Provinz)|Phitsanulok]]
|}

=== Wichtige Flüsse ===
* [[Mekong]]
* [[Mae Nam Loei]] (Loei-Fluss)

=== Klima ===
Das Klima ist [[Tropen|tropisch]]-[[Monsun|monsunal]]. Die höchste Temperatur lag bei 43,3&nbsp;°C, die tiefste, in Thailand jemals gemessene Temperatur bei −1,3&nbsp;°C. Die relativ niedrigen Temperaturen der Wintermonate liegen an der Nord-Süd-Ausrichtung der Täler, die den kalten Festlandswinden aus China kaum Schutz bieten.

Daten für 2009: Die Höchsttemperatur im Jahr 2009 betrug 39,4&nbsp;°C, die tiefste Temperatur wurde mit 7,0&nbsp;°C gemessen. An 125 Regentagen fielen in demselben Jahr 1347,8&nbsp;[[Millimeter|mm]] Niederschlag.

== Wirtschaft und Bedeutung ==
Im Jahr 2011 (2010) betrug das „Gross Provincial Product“ ([[Bruttoinlandsprodukt]]) der Provinz 35.240 (30.067)
&nbsp;Millionen [[Baht]], das GPP per Capita betrug 2011 53.279 Baht.<ref name=grpgpp>{{Webarchiv|url=http://www.nesdb.go.th/Portals/0/eco_datas/account/gpp/TS_Data/All%20regions_1995-2011.rar |wayback=20131005184715 |text=Gross Regional and Provincial Product 1995-2011: Komplette Daten als zip. |archiv-bot=2019-04-28 04:49:29 InternetArchiveBot }}</ref>

Der Mindestlohn in der Provinz beträgt 347 Baht pro Tag (etwa 9,27 €; Stichtag 1. Januar 2025).

=== Daten ===
Die unten stehende Tabelle zeigt den Anteil der Wirtschaftszweige am ''Gross Provincial Product'' in Prozent.
{| class="wikitable"
! Wirtschaftszweig
! 2006
! 2007
! 2008
|- 
||Landwirtschaft||33,1 || 35,4 || 35,7
|- 
||Industrie|| 2,6 || 3,1 || 3,0
|- 
||Andere||64,3 || 61,5 || 61,3
|}
<small>Alle Angaben in %<ref name=":1">''Thailand in Figures 2011''. Nonthaburi: Alpha Research 13. A. 2011. ISBN 9786169021193</ref></small>

=== Landnutzung ===
Für die Provinz ist die folgende Landnutzung dokumentiert:<ref name=":1" />
* Waldfläche: 2.454.052 [[Rai (Fläche)|Rai]] (1.533,8&nbsp;km²), 34,4 % der Gesamtfläche
* Landwirtschaftlich genutzte Fläche: 2.712.082 Rai (1.695,1&nbsp;km²), 38,0 % der Gesamtfläche
* Nicht klassifizierte Fläche: 1.974.249 Rai (1.233,9&nbsp;km²), 27,7 % der Gesamtfläche

Die Provinz Loei hat insgesamt 325 [[Feuchtgebiet]]e mit einer Fläche von 19,5&nbsp;km², die mehr oder weniger intensiv für die [[Landwirtschaft]] genutzt werden.<ref>Edmund J. V. Oh, Blake D. Ratner, Simon Bush, Komathi Kolandai und Terence Y. Too (Hrsg.): ''Wetlands Governance in the Mekong Region : country reports on the legal-institutional framework and economic valuation of aquatic resources''. 2005.</ref>

Wichtige Produkte sind neben dem [[Reis]]: [[Mais]], [[Zuckerrübe]]n, [[Tapioka]], [[Baumwolle]], [[Soja]], [[Mungbohne]]n, [[Tamarinde]], [[Longan]] und [[Litschibaum|Litschi]]. Auch gibt es mehrere große Weinanbaugebiete.
Seit einigen Jahren wird der Anbau von Gummibäumen zur Ernte von Rohgummi als einträglicher Erwerbszweig genutzt.

== Verkehr ==
=== Flughafen ===
[[Flughafen Loei]]

=== Busverkehr ===
Loei Bus Terminal

=== Fernstraßen ===
* [[Thailand Route 201|Route 201]]
* [[Thailand Route 203|Route 203]]
* [[Thailand Route 210|Route 210]]
* [[Thailand Route 211|Route 211]]

== Bildungseinrichtungen ==
* [[Rajabhat-Universität Loei|Loei Rajabhat University]]
* Loei Technical College
* Loei Vocation College

== Gesundheitseinrichtungen ==
* Chiang Khan Hospital in Chiang Khan
* Tha Li Hospital in Tha Li
* Loei Hospital in Loei
* Loei Ram Hospital in Loei
* Chittawet Loei Hospital in Loei
* Wang Saphung Hospital in Wang Saphung
* Pha Khao Hospital in Pha Khao

== Geschichte ==
Die Gegend war in der geschichtlichen Zeit Teil des laotischen Königreiches [[Lan Chang|Lan Xang]].

Die Provinzhauptstadt wurde 1853 von König [[Mongkut]] ''(Rama IV.)'' nach sorgfältiger Planung gegründet, um die wachsende Bevölkerung der Umgegend ausreichend verwalten zu können. Im Zuge der großen Verwaltungsreform von König [[Chulalongkorn]] ''(Rama V.)'' wurde Loei 1907 als Provinz ([[Changwat]]) etabliert.

== Sehenswürdigkeiten ==
[[Bild:Chiang Khan.jpg|mini|Altstadt von Chiang Khan am Mekong]]
[[Bild:thailand 484 song khon.jpg|mini|Wasserfall Song Khon, Amphoe Dan Sai]]

(''Siehe auch entsprechenden Eintrag in [[Loei]])''
* Der Waldtempel [[Wat Pa Huai Lat]] in Tambon San Tom, [[Amphoe Phu Ruea]]
* [[Phra That Si Song Rak]] – (''siehe [[Loei (Provinz)#Symbole|Siegel]]''), am [[Mae Nam Man]] (Thai: {{lang|th|แม่น้ำหมัน}} – ''Man-Fluss'') im [[Amphoe Dan Sai]] gelegene Ruine, mit einem Chedi von etwa 30&nbsp;Metern Höhe
* Kaeng Khut Khu (Thai: {{lang|th|แก่งคุดคู้}} – „Gewundene Stromschnelle“) – [[Stromschnelle]] im [[Mekong]] ([[Amphoe Chiang Khan]]) mit vielfarbigen, glattgeschliffenen Felsen
* die Stadt Chiang Khan am Mekong – sehr schöne alte Holzbauten
* Feste:
** [[Baumwolle|Baumwollblüte]] – im Februar, mit [[Prozession]] in malerischen Baumwollgewändern und -kostümen sowie einem Schönheitswettbewerb
* [[Nationalparks in Thailand|Nationalparks]] und Naturschutzgebiete:
** [[Phu Kradueng]] – Hochplateau, außergewöhnlich in Thailand wegen des gemäßigten Klimas und den damit einhergehenden Vegetationsformen, etwa 70&nbsp;Kilometer von Loei entfernt im [[Amphoe Phu Kradueng]] auf einer durchschnittlichen Höhe von 1325&nbsp;Metern
** Phu Luang Wildreservat ''(Phu Luang Wildlife Sanctuary)'' mit zahlreichen Tierarten, unter anderem Elefanten, Tiger, Bären, liegt etwa 1550&nbsp;Meter über dem Meeresspiegel

== Symbole ==
[[Bild:พระธาตุศรีสองรัก 1.jpg|mini|hochkant|Chedi des Wat Phra That Si Song Rak, Wahrzeichen der Provinz]]
Das Siegel der Provinz zeigt den [[Chedi]] Phra That Si Song Rak, der 1560 von König [[Chakkraphat]] von [[Königreich Ayutthaya|Ayutthaya]] und König [[Sai Setthathirath I.]] von [[Lan Xang]] erbaut wurde, um ihre Kooperation zu demonstrieren und auch die Grenze zwischen beiden Reichen zu markieren.

Der lokale Baum ist die [[Kiefern|Kiefer]] ''[[Pinus kesiya]]''.

Der Wahlspruch der Provinz Loei lautet:
:„Loei, die Provinz in hohen Bergketten,
:Schöne Blumen blühen in Winter, Sommer und Regenzeit,
:Die kühlste Stadt, wo die Temperaturen immer fallen,
:bis nahe an den Gefrierpunkt, was uns abkühlt.“

== Verwaltungseinheiten ==
=== Provinzverwaltung ===
Die Provinz Loei ist in 14 ''[[Amphoe]]'' („Bezirke“ oder „Landkreise“) gegliedert. Diese sind weiter unterteilt in 89 ''[[Tambon]]'' („Unterbezirke“ oder „Gemeinden“) und 839 ''[[Muban]]'' („Dörfer“).
{|
|
{| class="wikitable"
! Nr.
! ''Amphoe''
! Thai
! &nbsp;
! Nr.
! ''Amphoe''
! Thai
|- 
|| {{0}}1 || [[Amphoe Mueang Loei]] || {{lang|th|อำเภอเมืองเลย}} ||
|| {{0}}8 || [[Amphoe Tha Li|Tha Li]] || {{lang|th|อำเภอท่าลี่}}
|- 
|| {{0}}2 || [[Amphoe Na Duang|Na Duang]] || {{lang|th|อำเภอนาด้วง}} ||
|| {{0}}9 || [[Amphoe Wang Saphung|Wang Saphung]] || {{lang|th|อำเภอวังสะพุง}}
|- 
|| {{0}}3 || [[Amphoe Chiang Khan|Chiang Khan]] || {{lang|th|อำเภอเชียงคาน}} ||
|| 10 || [[Amphoe Phu Kradueng|Phu Kradueng]] || {{lang|th|อำเภอภูกระดึง}}
|- 
|| {{0}}4 || [[Amphoe Pak Chom|Pak Chom]] || {{lang|th|อำเภอปากชม}} ||
|| 11 || [[Amphoe Phu Luang|Phu Luang]] || {{lang|th|อำเภอภูหลวง}}
|- 
|| {{0}}5 || [[Amphoe Dan Sai|Dan Sai]] || {{lang|th|อำเภอด่านซ้าย}} ||
|| 12 || [[Amphoe Pha Khao|Pha Khao]] || {{lang|th|อำเภอผาขาว}}
|- 
|| {{0}}6 || [[Amphoe Na Haeo|Na Haeo]] || {{lang|th|อำเภอนาแห้ว}} ||
|| 13 || [[Amphoe Erawan|Erawan]] || {{lang|th|อำเภอเอราวัณ}}
|- 
|| {{0}}7 || [[Amphoe Phu Ruea|Phu Ruea]] || {{lang|th|อำเภอภูเรือ}} ||
|| 14 || [[Amphoe Nong Hin|Nong Hin]] || {{lang|th|อำเภอหนองหิน}}
|}
| [[Bild:Amphoe Loei.svg|mini|hochkant|Karte der Amphoe]]
|}

=== Lokalverwaltung ===
Für das ganze Gebiet der Provinz besteht eine [[Verwaltungsgliederung Thailands#Lokalverwaltung|Provinz-Verwaltungsorganisation]] ({{lang|th|องค์การบริหารส่วนจังหวัด}}, kurz {{lang|th|อบจ.}}, ''Ongkan Borihan suan Changwat''; englisch ''Provincial Administrative Organization'', PAO).

In der Provinz gibt es zwei [[Thesaban#Stadt|Thesaban Mueang]] ({{lang|th|เทศบาลเมือง}} – „Städte“): [[Loei]] ({{lang|th|เทศบาลเมืองเลย}}) und Wang Saphung ({{lang|th|เทศบาลเมืองวังสะพุง}}).

Daneben gibt es 19 [[Thesaban#Kleinstadt|Thesaban Tambon]] ({{lang|th|เทศบาลตำบล}} – „Kleinstädte“).<ref>[http://stat.dopa.go.th/xstat/p5542_01.html Department of Provincial Administration]: Stand 2012 (auf Thai)</ref>

== Einzelnachweise ==
<references />

== Literatur ==
* ''Thailand in Figures 2011''. Nonthaburi: Alpha Research 13. A. 2011. ISBN 9786169021193

== Weblinks ==
{{Commonscat|Loei Province|Loei}}
* [http://www.loei.go.th/ Website der Provinz] (auf Thai)
* [http://www.mapofthailand.org/wp-content/uploads/2010/01/LOEI-TOURIST-MAP.gif Übersichtskarte der Provinz] (Bezeichnungen auf Englisch und Thai) [zuletzt abgerufen am 13. November 2013]
* [http://de.tourismthailand.org/Where-to-Go/Loei Touristische Informationen zur Provinz Loei] – Seite der [[Tourism Authority of Thailand]] TAT (auf Englisch)

{{Navigationsleiste Provinzen in Thailand}}

{{Coordinate|article=/|NS=17/29/12/N|EW=101/43/10/E|type=adm1st|region=TH-42}}

[[Kategorie:Thailändische Provinz]]
[[Kategorie:Provinz Loei| ]]
[[Kategorie:Mekong]]
[[Kategorie:Isan]]
```



# Advanced wait group #

AWG -  advanced version of wait group

Added features: 

* execution timeout
* cancel and deadline with context
* ability to return errors
* panic handling from goroutines

## Usage: ##


```
#!go
 	wg := awg.AdvancedWaitGroup{}
	
	// Add function one
	wg.Add(func() error {
		//Logic
		return nil
	})

	// Add function two
	wg.Add(func() error {
		//Another Logic
		return nil
	})
	
	wg.Start()

```


### Getting errors (or one error): ###


```
#!go
	wg := awg.AdvancedWaitGroup{}
	
	// Add function one
	wg.Add(func() error {
		//Logic
		return nil
	})

	// Add function two
	wg.Add(func() error {
		//Another Logic
		return nil
	})
	
        // Taking one error make sense if you use *.SetStopOnError(true)* option - see below
        var err error
	err = wg.SetStopOnError(true).Start().GetLastError()


	// Taking all errors
	var errs []error
	errs = wg.Start().GetAllErrors()

```



### You can add slice of functions to exec in parallel threads: ###


```
#!go

	wg := awg.AdvancedWaitGroup{}

	functions := []awg.WaitgroupFunc{
		func() error {
			//Logic
			return nil
		},
		func() error {
			//Another Logic
			return nil
		},
	}
	
	// Add function one
	wg.AddSlice(functions)

	wg.Start()
```


### You can set timeout for execution: ###


```
#!go

	wg := awg.AdvancedWaitGroup{}
	
	// Add function one
	wg.Add(func() error {
		//Logic
		return nil
	})

	wg.SetTimeout(time.Minute).Start()

```


### You can break execution after first error: ###


```
#!go

	wg := awg.AdvancedWaitGroup{}
	
	// Add function one
	wg.Add(func() error {
		//Logic
		return nil
	})

	// Add function two
	wg.Add(func() error {
		//Another Logic
		return nil
	})

	wg.SetStopOnError(true).Start()
```



### You can reset state by *.Reset()* function ###
