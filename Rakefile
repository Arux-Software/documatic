require 'rake/clean'
require 'rake/testtask'
require 'rdoc/task'
require 'rubygems/package_task'

spec = Gem::Specification.load('documatic.gemspec') or abort 'Cannot load documatic.gemspec'

Gem::PackageTask.new(spec) do |package|
  package.need_tar = true
  package.need_zip = true
end

task default: :gem

RDoc::Task.new do |rdoc|
  rdoc.rdoc_files.include(*spec.extra_rdoc_files, 'lib/**/*.rb')
  rdoc.main = 'README'
  rdoc.title = 'Documatic'
  rdoc.rdoc_dir = 'doc/rdoc'
end

Rake::TestTask.new do |t|
  t.test_files = FileList['test/**/*.rb']
end
