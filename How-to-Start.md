#### Installing the prerequisites on Linux without root using Linuxbrew
1. Install Linuxbrew to your home path following the instructions at https://docs.brew.sh/Homebrew-on-Linux.
2. Get all the dependencies: `brew install --force-bottle cmake gcc@9 libomp jemalloc boost htslib`
4. Then set the environment variables accordingly:
```
echo "\
# Use gcc-9 with cmake
export CC=\"\$(which gcc-9)\"
export CXX=\"\$(which g++-9)\"
" >> $( [[ "$OSTYPE" == "darwin"* ]] && echo ~/.bash_profile || echo ~/.bashrc )
```
5. Everything is ready. Now compile metagraph as described in https://github.com/ratschlab/metagraph#compile.