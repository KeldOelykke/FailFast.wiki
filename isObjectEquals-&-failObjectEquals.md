[ObjectEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		Object referenceA = null;
		Object referenceB = null;
		try
		{
			if(checker.isObjectEquals(this, referenceA, referenceB))
			{
				failer.failObjectEquals(this, "referenceA", "referenceB");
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
	public void testObjectEqualsFailMessage() {
		Object referenceA = new Object();
		Object referenceB = referenceA;
		try
		{
			if(checker.isObjectEquals(this, referenceA, referenceB))
			{
				failer.failObjectEquals(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testObjectEqualsNoFail() {
		Object referenceA = new Object();
		Object referenceB = new Object();
		if(checker.isObjectEquals(this, referenceA, referenceB))
		{
			failer.failObjectEquals(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ObjectEqualsTest.testObjectEqualsFailNoMessage: Object 'referenceA'(null) is equal to object 'referenceB'(null).*

*ObjectEqualsTest.testObjectEqualsFailMessage: Object 'referenceA'(java.lang.Object@554ff490) is equal to object 'referenceB'(java.lang.Object@554ff490). Extra info goes here.*
