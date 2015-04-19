[IntegerSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Integer referenceA = null;
		Integer referenceB = null;
		try
		{
			if(checker.isIntegerSame(this, referenceA, referenceB))
			{
				failer.failIntegerSame(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailMessage() {
		Integer referenceA = new Integer(1);
		Integer referenceB = referenceA;
		try
		{
			if(checker.isIntegerSame(this, referenceA, referenceB))
			{
				failer.failIntegerSame(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectSameNoFail() {
		Integer referenceA = new Integer(1);
		Integer referenceB = new Integer(1); // A & B not same reference, but they are equals 
		if(checker.isIntegerSame(this, referenceA, referenceB))
		{
			failer.failIntegerSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerSameTest.testObjectSameFailNoMessage: Integer 'referenceA'(null) is same as Integer 'referenceB'(null).*

*IntegerSameTest.testObjectSameFailMessage: Integer 'referenceA'(1) is same as Integer 'referenceB'(1). Extra info goes here.*