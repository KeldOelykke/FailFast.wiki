[ObjectNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Object referenceA = null;
		Object referenceB = new Object();
		try
		{
			if(checker.isObjectNotSame(this, referenceA, referenceB))
			{
				failer.failObjectNotSame(this, "referenceA", "referenceB");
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
	public void testObjectNotSameFailMessage() {
		Object referenceA = new Object();
		Object referenceB = new Object();
		try
		{
			if(checker.isObjectNotSame(this, referenceA, referenceB))
			{
				failer.failObjectNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testObjectNotSameNoFail() {
		Object referenceA = "a";
		Object referenceB = "a"; // these get same reference because of hashcode of "a"
		if(checker.isObjectNotSame(this, referenceA, referenceB))
		{
			failer.failObjectNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ObjectNotSameTest.testObjectNotSameFailMessage: Object 'referenceA'(java.lang.Object@6946a317) is NOT same as object 'referenceB'(java.lang.Object@1c7d7100). Extra info goes here.*

*ObjectNotSameTest.testObjectNotSameFailNoMessage: Object 'referenceA'(null) is NOT same as object 'referenceB'(java.lang.Object@3770bdf7).*
