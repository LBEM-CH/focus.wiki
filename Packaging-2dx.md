The following applies to version 3.5.0

# OSX

Assuming 2dx is built in ${build_dir} and installed in ${intall_dir} and compiled on ${OS_VERSION}

./build_all ${build_dir} ${install_dir} ON

cd ${build_dir}

sh packaging/change_dylibs.sh ${install_dir}

sh packaging/osx_package_builder.sh ${install_dir} ${build_dir}/packages \`cat current.version | tr -d "\\n"\`

dmg_name=\`find ./packages -maxdepth 1 -name "*.dmg"\`

dmg_basename=\`basename ${dmg_name} .dmg\`

cp ./packages/${dmg_basename}.dmg ./packages/${dmg_basename}-${OS_VERSION}.dmg
    
sh ./packaging/upload_to_server.sh ./packages/${dmg_basename}-${OS_VERSION}.dmg "http://www.2dx.unibas.ch/download/2dx-software/2dx-for-mac-.pkg"


