PS C:\lernen\btvn\ADV\ss1\bai1> node tao_repo.js
node:internal/modules/cjs/loader:1607
throw err;
^

Error: Cannot find module 'C:\lernen\btvn\ADV\ss1\bai1\tao_repo.js'
at Module._resolveFilename (node:internal/modules/cjs/loader:1603:15)
at wrapResolveFilename (node:internal/modules/cjs/loader:1145:27)
at defaultResolveImplForCJSLoading (node:internal/modules/cjs/loader:1169:10)
at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1196:12)
at Module._load (node:internal/modules/cjs/loader:1370:5)
at wrapModuleLoad (node:internal/modules/cjs/loader:261:19)
at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:171:5)
at node:internal/main/run_main_module:33:47 {
code: 'MODULE_NOT_FOUND',
requireStack: []
}

Node.js v26.13.1
PS C:\lernen\btvn\ADV\ss1\bai1> cd starter
cd : Cannot find path 'C:\lernen\btvn\ADV\ss1\bai1\starter' because it does not exist.
At line:1 char:1
+ cd starter
+ ~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (C:\lernen\btvn\ADV\ss1\bai1\starter:String) [Set-Location], ItemNotFoundException
    + FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.SetLocationCommand

PS C:\lernen\btvn\ADV\ss1\bai1> cd C4\          
PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd starter\
PS C:\lernen\btvn\ADV\ss1\bai1\C4\starter> node tao_repo.js
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
M src/app.js
M src/tasks.js
M test/filters.test.js
PS C:\lernen\btvn\ADV\ss1\bai1\C4\starter> cdd .
cdd : The term 'cdd' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was
included, verify that the path is correct and try again.
At line:1 char:1
+ cdd .
+ ~~~
    + CategoryInfo          : ObjectNotFound: (cdd:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\lernen\btvn\ADV\ss1\bai1\C4\starter> cd ..
PS C:\lernen\btvn\ADV\ss1\bai1\C4> node kiem_tra.js
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
Đạt      Thư mục là một repo git
Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
Chưa đạt Có đúng một commit mới sau commit gốc
git log có 1 commit.
Chưa đạt Commit mới có thông điệp "In thời điểm cập nhật"
Thông điệp commit mới nhất: Thêm hàm đánh dấu việc đã xong (4/4 test)
Chưa đạt Commit mới chỉ đổi src/app.js
Commit mới đổi: (không tệp nào)
Chưa đạt Dòng in thời điểm cập nhật của Nam nằm trong commit mới
src/app.js trong commit mới nhất chưa giống bản của Nam (bản gốc thêm đúng một dòng console.log).
Chưa đạt src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
Còn khác commit gốc: src/tasks.js, test/filters.test.js
Chưa đạt git status --short không in gì (working tree clean)
git status --short:
M src/app.js
M src/tasks.js
M test/filters.test.js
Chưa đạt npm test: 4 test, 4 qua
tests 4, pass 2, fail 2
Kết quả: 2/9 mục đạt               git log --oneline
fatal: not a git repository (or any of the parent directories): .git
PS C:\lernen\btvn\ADV\ss1\bai1\C4> git log --oneline
fatal: not a git repository (or any of the parent directories): .git
PS C:\lernen\btvn\ADV\ss1\bai1\C4> node kiem_tra.js
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
Đạt      Thư mục là một repo git
Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
Chưa đạt Có đúng một commit mới sau commit gốc
git log có 1 commit.
Chưa đạt Commit mới có thông điệp "In thời điểm cập nhật"
Thông điệp commit mới nhất: Thêm hàm đánh dấu việc đã xong (4/4 test)
Chưa đạt Commit mới chỉ đổi src/app.js
Commit mới đổi: (không tệp nào)
Chưa đạt Dòng in thời điểm cập nhật của Nam nằm trong commit mới
src/app.js trong commit mới nhất chưa giống bản của Nam (bản gốc thêm đúng một dòng console.log).
Chưa đạt src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
Còn khác commit gốc: src/tasks.js, test/filters.test.js
Chưa đạt git status --short không in gì (working tree clean)
git status --short:
M src/app.js
M src/tasks.js
M test/filters.test.js
Chưa đạt npm test: 4 test, 4 qua
tests 4, pass 2, fail 2
Kết quả: 2/9 mục đạt
PS C:\lernen\btvn\ADV\ss1\bai1\C4> git status --short
fatal: not a git repository (or any of the parent directories): .git
PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd .\todo-c4\
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> git status --short
M src/app.js
M src/tasks.js
M test/filters.test.js
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> node kiem_tra.js
node:internal/modules/cjs/loader:1607
throw err;
^

Error: Cannot find module 'C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4\kiem_tra.js'
at Module._resolveFilename (node:internal/modules/cjs/loader:1603:15)
at wrapResolveFilename (node:internal/modules/cjs/loader:1145:27)
at defaultResolveImplForCJSLoading (node:internal/modules/cjs/loader:1169:10)
at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1196:12)
at Module._load (node:internal/modules/cjs/loader:1370:5)
at wrapModuleLoad (node:internal/modules/cjs/loader:261:19)
at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:171:5)
at node:internal/main/run_main_module:33:47 {
code: 'MODULE_NOT_FOUND',
requireStack: []
}

Node.js v26.13.1
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> cd ..
PS C:\lernen\btvn\ADV\ss1\bai1\C4> node kiem_tra.js
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
Đạt      Thư mục là một repo git
Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
Chưa đạt Có đúng một commit mới sau commit gốc
git log có 1 commit.
Chưa đạt Commit mới có thông điệp "In thời điểm cập nhật"
Thông điệp commit mới nhất: Thêm hàm đánh dấu việc đã xong (4/4 test)
Chưa đạt Commit mới chỉ đổi src/app.js
Commit mới đổi: (không tệp nào)
Chưa đạt Dòng in thời điểm cập nhật của Nam nằm trong commit mới
src/app.js trong commit mới nhất chưa giống bản của Nam (bản gốc thêm đúng một dòng console.log).
Chưa đạt src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
Còn khác commit gốc: src/tasks.js, test/filters.test.js
Chưa đạt git status --short không in gì (working tree clean)
git status --short:
M src/app.js
M src/tasks.js
M test/filters.test.js
Chưa đạt npm test: 4 test, 4 qua
tests 4, pass 2, fail 2
Kết quả: 2/9 mục đạt
PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd .\todo-c4\
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> git restore src/task.js test/filters.test.js
error: pathspec 'src/task.js' did not match any file(s) known to git
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> git restore src/tasks.js test/filters.test.js
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> cd ..
PS C:\lernen\btvn\ADV\ss1\bai1\C4> node kiem_tra.js                             
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
Đạt      Thư mục là một repo git
Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
Chưa đạt Có đúng một commit mới sau commit gốc
git log có 1 commit.
Chưa đạt Commit mới có thông điệp "In thời điểm cập nhật"
Thông điệp commit mới nhất: Thêm hàm đánh dấu việc đã xong (4/4 test)
Chưa đạt Commit mới chỉ đổi src/app.js
Commit mới đổi: (không tệp nào)
Chưa đạt Dòng in thời điểm cập nhật của Nam nằm trong commit mới
src/app.js trong commit mới nhất chưa giống bản của Nam (bản gốc thêm đúng một dòng console.log).
Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
Chưa đạt git status --short không in gì (working tree clean)
git status --short:
M src/app.js
Đạt      npm test: 4 test, 4 qua
Kết quả: 4/9 mục đạt
PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd ..  
PS C:\lernen\btvn\ADV\ss1\bai1> cd C4\
PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd .\todo-c4\
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> npm test

> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.1186ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.1149ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.1768ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.9197ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 90.6414
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> cd ..
PS C:\lernen\btvn\ADV\ss1\bai1\C4> node kiem_tra.js
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
Đạt      Thư mục là một repo git
Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
Chưa đạt Có đúng một commit mới sau commit gốc
git log có 1 commit.
Chưa đạt Commit mới có thông điệp "In thời điểm cập nhật"
Thông điệp commit mới nhất: Thêm hàm đánh dấu việc đã xong (4/4 test)
Chưa đạt Commit mới chỉ đổi src/app.js
Commit mới đổi: (không tệp nào)
Chưa đạt Dòng in thời điểm cập nhật của Nam nằm trong commit mới
src/app.js trong commit mới nhất chưa giống bản của Nam (bản gốc thêm đúng một dòng console.log).
Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
Chưa đạt git status --short không in gì (working tree clean)
git status --short:
M src/app.js
Đạt      npm test: 4 test, 4 qua
Kết quả: 4/9 mục đạt
PS C:\lernen\btvn\ADV\ss1\bai1\C4> git add .      
fatal: not a git repository (or any of the parent directories): .git
PS C:\lernen\btvn\ADV\ss1\bai1\C4> git add .\todo-c4\src\      
fatal: not a git repository (or any of the parent directories): .git
PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd cd .\todo-c4\
Set-Location : A positional parameter cannot be found that accepts argument '.\todo-c4\'.
At line:1 char:1
+ cd cd .\todo-c4\
+ ~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (:) [Set-Location], ParameterBindingException
    + FullyQualifiedErrorId : PositionalParameterNotFound,Microsoft.PowerShell.Commands.SetLocationCommand

PS C:\lernen\btvn\ADV\ss1\bai1\C4> cd .\todo-c4\
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> git add .\src\app.js  
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> git commit -m "In thời điểm cập nhật"
[main 45a0fb5] In thời điểm cập nhật
1 file changed, 1 insertion(+)
PS C:\lernen\btvn\ADV\ss1\bai1\C4\todo-c4> cd ..
PS C:\lernen\btvn\ADV\ss1\bai1\C4> node kiem_tra.js                     
Bài C4 - Quay lui mà giữ dòng của mình - kiểm repo todo-c4
Đạt      Thư mục là một repo git
Đạt      Commit gốc "Thêm hàm đánh dấu việc đã xong (4/4 test)" còn ở đầu lịch sử
Đạt      Có đúng một commit mới sau commit gốc
Đạt      Commit mới có thông điệp "In thời điểm cập nhật"
Đạt      Commit mới chỉ đổi src/app.js
Đạt      Dòng in thời điểm cập nhật của Nam nằm trong commit mới
Đạt      src/tasks.js và test/filters.test.js đã về đúng bản của commit gốc
Đạt      git status --short không in gì (working tree clean)
Đạt      npm test: 4 test, 4 qua
Kết quả: 9/9 mục đạt
Mọi mục đã đạt. Nhớ hoàn thành phần trả lời bằng chữ nếu đề yêu cầu.