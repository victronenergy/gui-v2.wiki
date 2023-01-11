find . -name "*.qml" -exec grep "//%" {} \; | sed -Ez 's/[[:blank:]]+([/])//g' | sort
