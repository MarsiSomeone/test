
    Скачайте библиотеку boost с помощью утилиты wget. Адрес для скачивания https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz.
    
    wget https://nodejs.org/dist/v6.11.5/node-v6.11.5-linux-x64.tar.xz
    
    
    Разархивируйте скаченный файл в директорию ~/boost_1_69_0
    
    tar -xf node-v6.11.5-linux-x64.tar.xz

    
    
    Подсчитайте количество файлов в директории ~/boost_1_69_0 не включая вложенные директории. Answer:18
    
    find . -maxdepth 1 -type f | wc -l

    
    Подсчитайте количество файлов в директории ~/boost_1_69_0 включая вложенные директории. Answer:61470

    find .  -type f | wc -l
    
    Подсчитайте количество заголовочных файлов, файлов с расширением .cpp, сколько остальных файлов (не заголовочных и не .cpp). 
    
    find . -type f \( -name "*.h" -o -name "*-hpp" -o -name "*.hxx" \) | wc -l
296

find . -type f -name "*.cpp" | wc -l
13789

   find . -type f !  \( -name "*.h" -o -name "*-hpp" -o -name "*.hxx" -o -name "*.cpp"  \) | wc -l
47385
 
    
    Найдите полный пусть до файла any.hpp внутри библиотеки boost.
    Answer:
    
find ~/boost_1_69_0 -name "any.hpp" -type f
/home/marsi/boost_1_69_0/boost/any.hpp
/home/marsi/boost_1_69_0/boost/spirit/home/support/algorithm/any.hpp
/home/marsi/boost_1_69_0/boost/xpressive/detail/utility/any.hpp
/home/marsi/boost_1_69_0/boost/type_erasure/any.hpp
/home/marsi/boost_1_69_0/boost/hana/any.hpp
/home/marsi/boost_1_69_0/boost/hana/fwd/any.hpp
/home/marsi/boost_1_69_0/boost/proto/detail/any.hpp
/home/marsi/boost_1_69_0/boost/fusion/algorithm/query/any.hpp
/home/marsi/boost_1_69_0/boost/fusion/algorithm/query/detail/any.hpp
/home/marsi/boost_1_69_0/boost/fusion/include/any.hpp



    Выведите в консоль все файлы, где упоминается последовательность boost::asio. 
    Answer: in file aaa.txt
    grep -r -n "boost::asio" --include "*" ~/boost_1_69_0 > /home/marsi/aaa.txt 


    
    
    Скомпилирутйе boost. Можно воспользоваться инструкцией или ссылкой.
    
    ./bootstrap.sh
    ./b2

    
    Перенесите все скомпилированные на предыдущем шаге статические библиотеки в директорию ~/boost-libs.
    mkdir -r ~/boost-libs
    find ~/boost_1_69_0/stage/lib -name "*.a" -exec cp {} ~/boost-libs/ \;
    
    Подсчитайте сколько занимает дискового пространства каждый файл в этой директории. 
    ls -lh ~/boost-libs/
    итого 27M


    
    
    Найдите топ10 самых "тяжёлых". Answer: 
    cd ~/boost-libs/
    ls -S | head -10


libboost_wave.a
libboost_regex.a
libboost_math_tr1l.a
libboost_test_exec_monitor.a
libboost_unit_test_framework.a
libboost_math_tr1f.a
libboost_locale.a
libboost_program_options.a
libboost_serialization.a
libboost_graph.a

